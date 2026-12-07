# Hugging Face Trending Models Digest 2026-12-07

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-07 07:39 UTC

---

### Today's Highlights

The trending list for December 7, 2026, is dominated by the release of Qwen4 and Gemma4 families, signaling a strong push toward multimodal reasoning and specialized efficiency. Qwen4-35B-A3B variants lead in absolute popularity, while Google's MedGemma and cell Gemma variants highlight the growing integration of AI into biology and healthcare. Notably, the community is actively experimenting with quantization and "uncensored" variants of large MoE models, reflecting a maturing ecosystem focused on accessibility and domain-specific tuning. Lightricks' LTX-2.5 remains a standout outlier, dominating the image-to-video space with massive download numbers.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 6,013 | 102,783 | The flagship model of the list, a Mixture-of-Experts (MoE) model capable of image-text-to-text processing, trending due to its massive scale and versatility. |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 21,118 | 4,305,162 | A massive predecessor in the Qwen3.5 family, trending due to its sheer download volume and conversational capabilities, serving as a benchmark for the new Qwen4 release. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 921 | 11,332 | A MoE-focused text-generation model trending for its efficiency and specialized architecture, representing the competitive open-source LLM space. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 511 | 5,446 | A medical-focused multimodal model trending for its specialized it (instruction-tuned) variant designed for image-text tasks in healthcare. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 360 | 4,575 | Similar to the 26B variant, this E4B (Expert Mixture) model is trending for its "any-to-any" processing capabilities in the medical domain. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,529 | 3,151,674 | The undisputed king of image-to-video generation, trending due to its high-fidelity output and versatility (text-to-video, video-to-video). |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,585 | 25,432 | A model trending for its ability to generate unlimited SVG vectors from text, representing a shift toward resolution-independent AI graphics. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,065 | 350,195 | A multimodal model trending for its "loop" architecture, designed for iterative image-text generation and conversational contexts. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 669 | 14,517 | A specialized model trending in the biology domain, leveraging the Gemma4 architecture for text-generation tasks related to cellular analysis. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 511 | 5,446 | Listed again here for its multimodal image-text capabilities specifically tuned for medical conversational AI. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 752 | 7,498 | A specialized embedding model trending for its multimodal capabilities, supporting video-text and text-to-video retrieval tasks. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 730 | 12,872 | A document processing model trending for its v2 update, improving text extraction and structure understanding from complex documents. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,186 | 10,023 | A super-resolution model trending for its integration with the Kandinsky pipeline, enhancing image detail and fidelity. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 533 | 19,160 | An OCR-vision-language model trending for its integration with ERNIE4.5, improving text detection and recognition in diverse images. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 304 | 1,456 | A feature-extraction model trending for its "language-flow" approach, offering a novel take on tokenization and representation. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,227 | 11,246,009 | The most downloaded GGUF quantization of the Qwen4 suite, trending for making the massive 35B MoE model accessible on consumer hardware. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 1,196 | 1,876,298 | An uncensored GGUF variant trending for its role in the "local AI" movement, providing restricted-free text generation. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 781 | 228,587 | An "abliterated" (heavily modified) GGUF model trending for pushing the boundaries of local LLM customization and alignment. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 295 | 777,324 | Another ablated GGUF variant trending for its specific "UD" (Uncensored/Distillation) quantization approach. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,366 | 1,163,594 | A ternary-quantized model trending for its extreme 2-bit compression, balancing very low resource usage with retained capability. |

### Ecosystem Signal

The 2026 Hugging Face trend data reveals a consolidated momentum around **Mixture-of-Experts (MoE) architectures**, specifically the Qwen4 and Gemma4 families, which are driving the "biggest" engagement in terms of both likes and downloads. There is a clear dichotomy in activity: while the base models and their quantized GGUF counterparts are seeing explosive download numbers (often in the millions), the community is heavily invested in specialization. Google's MedGemma variants underscore AI's penetration into medical multimodality, while Lightricks' LTX-2.5 demonstrates that diffusion-based video generation remains a distinct, high-traffic niche. Furthermore, the surge in "abliterated" and "uncensored" GGUF files indicates a mature, bifurcated ecosystem where the primary trend is not just model size, but the fine-grained control users exert over model behavior through quantization formats like GGUF and AWQ, prioritizing local inference and privacy.

### Worth Exploring

1.  **Qwen/Qwen4-35B-A3B**: This is the definitive model to study right now. With 6,013 likes and 102,783 downloads, it represents the current state-of-the-art in open-weight multimodal MoE. Studying its architecture provides insight into the scaling laws and routing mechanisms of the next generation of large language models.
2.  **Lightricks/LTX-2.5**: For anyone interested in generative media, this model is essential. It is not just trending; it dominates the image-to-video sector with over 3 million downloads. It is worth exploring for its versatility in handling text-to-video and video-to-video tasks with high fidelity.
3.  **unsloth/Qwen4-35B-A3B-GGUF**: This quantization is a technical milestone. It bridges the gap between a 35-billion parameter MoE model and consumer-grade hardware, making advanced AI accessible without expensive GPUs. It is the best example of how the ecosystem is solving the "deployment problem" for massive models.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*