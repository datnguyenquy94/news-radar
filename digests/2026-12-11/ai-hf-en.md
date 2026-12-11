# Hugging Face Trending Models Digest 2026-12-11

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-11 14:42 UTC

---

### **Today's Highlights**

The Hugging Face leaderboard is currently dominated by the release of Qwen4 and the continued expansion of the MoE (Mixture of Experts) ecosystem. The newly launched **Qwen/Qwen4-35B-A3B** leads the pack with over 8,300 likes, signaling a strong industry shift toward larger, multimodal Mixture-of-Experts architectures. Meanwhile, the unsloth-optimized **unsloth/Qwen4-35B-A3B-GGUF** demonstrates the surging demand for quantized, locally runnable models, surpassing 24 million downloads. In the creative sector, **Lightricks/LTX-2.5** continues to dominate the image-to-video space with its high weekly like count, while specialized medical models like **google/medgemma-2-26B-A4B-it** are gaining traction in the biomedical sector.

### **Trending Models**

🧠 **Language Models (LLMs, chat models, instruction-tuned)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 8,314 | 244,580 | The flagship Qwen4 model, featuring a Mixture-of-Experts architecture that enables advanced multimodal reasoning with image and text inputs. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,338 | 24,144,575 | A highly optimized GGUF quantization of Qwen4, making the 35B parameter model accessible for local inference on consumer hardware. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 940 | 173,175 | An FP8 base model release of Qwen4, balancing precision and performance for research and deployment workflows. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 1,236 | 35,308 | A compact yet powerful MoE model from the MiniCPM series, praised for efficient text generation and strong reasoning capabilities. |

🎨 **Multimodal & Generation (image, video, audio, text-to-X)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,174 | 3,148,309 | A state-of-the-art diffusion model for image-to-video and text-to-video generation, leading the pack in weekly likes among video models. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,122 | 36,815 | A specialized model for SVG generation from text prompts, representing a significant push toward vector-based AI creativity. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 740 | 3,749 | The latest iteration of Ideogram's text-to-image model, focusing on improved fidelity and prompt adherence. |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 559 | 0 | A video generation model specialized for avatar and video-to-video editing, though currently showing zero download activity. |

🔧 **Specialized Models (code, math, medical, embeddings)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 831 | 10,807 | A specialized multimodal model for medical imaging and text, featuring a 26B parameter size with instruction tuning for clinical conversational tasks. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 718 | 11,419 | A larger E4B (Mixture-of-Experts) variant of MedGemma, designed for any-to-any multimodal tasks within the medical domain. |
| [Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage) | Cactus-Compute | 829 | 138,258 | An open-weight model focused on zero-shot object detection and image-to-text reasoning, notable for its generalist-agent capabilities. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 829 | 9,268 | A game-agent and generalist model trained to interact with environments via keyboard and mouse, bridging the gap between LLM reasoning and physical action. |

📦 **Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,338 | 24,144,575 | The most downloaded quantized model of the week, leveraging the unsloth engine for extreme compression while maintaining chat capabilities. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,429 | 349,429 | A "abliterated" (uncensored) variant of Qwen4, distributed in GGUF format for local, unrestricted use. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 830 | 4,166,320 | Another uncensored Qwen4 GGUF release, specifically optimized for the `llama.cpp` framework with uniform distillation techniques. |
| [LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA](https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA) | LPFchan | 434 | 26,682 | A LoRA adapter aimed at fixing multilingual capabilities within the Qwen4 MoE architecture, targeting low-resource language support. |

### **Ecosystem Signal**

The 2026 Hugging Face landscape reveals a maturing ecosystem divided between "scale and capability" and "accessibility and locality." The Qwen4 family, particularly the 35B-A3B variant, represents the current peak of Mixture-of-Experts development, offering a compelling alternative to dense models by activating only a subset of parameters per token. This is mirrored by the explosive growth of GGUF and quantized variants (like the unsloth and abliterated releases), which are breaking the 20B+ barrier for consumer-grade hardware. There is a clear bifurcation: proprietary giants are pushing multimodal frontiers (exemplified by Lightricks and Ideogram), while the open-weight community is rapidly optimizing these models for offline use. Notably, the medical sector is witnessing a surge in specialized multimodal models (MedGemma), indicating a shift toward domain-specific AI deployment rather than general-purpose assistants.

### **Worth Exploring**

1.  **Lightricks/LTX-2.5**: Worth studying for anyone interested in the current state of AI video generation. Its 15,000+ likes and 3 million+ downloads indicate it is the most adopted open-source model in the text-to-video space, offering a rare combination of high fidelity and text adherence that closes the gap with proprietary tools like Runway or OpenAI Sora.
2.  **unsloth/Qwen4-35B-A3B-GGUF**: This model is essential for practitioners looking to run a 35-billion parameter MoE model locally. The unsloth optimization bridge allows users to leverage the cutting-edge Qwen4 architecture without requiring datacenter-grade VRAM, making it a critical case study in efficient AI deployment.
3.  **google/medgemma-2-26B-A4B-it**: This model is worth exploring for developers in the healthcare or biotech sectors. As one of the few open-weight models offering instruction-tuned multimodal capabilities for medical imaging and conversation, it represents a significant step toward democratizing specialized AI tools outside of big pharma's walled gardens.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*