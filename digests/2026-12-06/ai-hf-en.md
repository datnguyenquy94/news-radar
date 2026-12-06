# Hugging Face Trending Models Digest 2026-12-06

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-06 07:01 UTC

---

### Today's Highlights

The Hugging Face leaderboard is currently dominated by Qwen4 and MoE architectures, with **Qwen/Qwen4-35B-A3B** leading the pack at over 5,300 likes. A significant trend this week is the explosion of GGUF quantizations, particularly for the Qwen4 family, enabling local deployment on consumer hardware. Multimodal capabilities are also surging, highlighted by **Lightricks/LTX-2.5** which leads in image-to-video generation downloads. Furthermore, specialized models in medicine and OCR are gaining traction, reflecting a mature ecosystem balancing general-purpose power with domain-specific efficiency.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 5,354 | 63,617 | A Mixture-of-Experts (MoE) model leading the leaderboard with image-text-to-text capabilities, representing the latest generation from the Qwen family. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 821 | 6,248 | A compact MoE model designed for text generation, offering a balance of performance and efficiency for diverse NLP tasks. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,520 | 335,645 | A conversational image-text-to-text model that has gained significant traction for its interactive capabilities and strong community engagement. |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,985 | 5,779,462 | A GGUF-quantized version of the Inkling-2-Mini, drastically increasing downloads by enabling low-vram inference on consumer GPUs. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,376 | 3,112,413 | The trending leader in image-to-video and text-to-video generation, leveraging diffusion models for high-quality visual content creation. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 800 | 9,381 | A super-resolution model focused on enhancing image details, part of the Kandinsky suite for advanced image processing. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 599 | 12,619 | A specialized text-generation model for biology, featuring gemma4_text architecture to support genomics and cellular research. |
| [higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B) | higurashi-ai | 1,310 | 15,964 | An audio-to-audio model enabling full-duplex speech-to-speech interaction, carving a niche in conversational AI voice technologies. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 571 | 10,472 | A document understanding model (Docling v2) specialized in processing and interpreting complex document formats. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 384 | 3,509 | A multimodal medical model (Gemini-inspired) designed for image and text analysis in a healthcare context. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 480 | 17,005 | An OCR and vision-language model integrating ERNIE4.5 for robust text recognition and document understanding. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 707 | 6,779 | A compact embedding model focused on multimodal retrieval, supporting both text-to-video and video-to-text search. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 1,883 | 7,423,061 | The most downloaded GGUF model this week, providing a quantized version of Qwen4-35B-A3B that enables local deployment on consumer hardware. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,307 | 1,100,607 | A pioneering 2-bit ternary quantization model, pushing the boundaries of extreme compression for LLMs. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 450 | 188,804 | A GGUF quantization of the abliterated (uncensored) Qwen4 model, catering to users seeking unrestricted local AI. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 195 | 0 | An experimental recurrent transformer model utilizing "looped" attention mechanisms for depth, though currently with zero downloads. |

### Ecosystem Signal

The current Hugging Face landscape is characterized by a fierce competition between general-purpose MoE giants and specialized, quantized models. The **Qwen4** family, particularly the 35B A3B configuration, is the undeniable leader, driving both research interest and practical deployment. A pivotal trend is the shift toward **GGUF and low-bit quantization**, evidenced by the massive download counts on unsloth and prism-ml variants, which democratize access to large models for users with limited VRAM. While open-weight models are closing the gap with proprietary APIs, there is a noticeable bifurcation: one path leads toward massive, multimodal foundational models (like LTX-2.5 and Qwen4), while the other focuses on lean, domain-specific tools for medicine and OCR. Finally, the rise of "uncensored" and "abliterated" fine-tunes indicates a growing, vocal segment of the community prioritizing model freedom and customization over safety guardrails.

### Worth Exploring

1.  **Lightricks/LTX-2.5**: This model is worth exploring for anyone interested in the cutting edge of generative video. Its ability to perform image-to-video, text-to-video, and video-to-video transformations within a single diffusion framework makes it a versatile tool for content creators and researchers looking to experiment with dynamic visual media without needing multiple specialized pipelines.
2.  **unsloth/Qwen4-35B-A3B-GGUF**: This is the definitive choice for developers looking to run a state-of-the-art LLM locally. The Qwen4 MoE architecture is at the forefront of performance, and the GGUF quantization provided by unsloth removes the hardware barriers, allowing inference on a single consumer GPU while maintaining impressive conversational and reasoning capabilities.
3.  **google/medgemma-2-26B-A4B-it**: This model is critical for those in the healthcare or biotech sectors. As a multimodal medical model, it bridges the gap between clinical imaging and textual patient data, offering a powerful tool for diagnosis assistance or biomedical research that is more integrated and specialized than general-purpose LLMs.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*