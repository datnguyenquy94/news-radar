# Hugging Face Trending Models Digest 2026-12-03

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-02 21:13 UTC

---

# Hugging Face Trending Models Digest (2026-12-03)

## Today's Highlights
The Hugging Face leaderboard shows a vibrant mix of major releases and specialized optimizations. Lightricks' LTX-2.5 dominates the image-to-video space with over 13,700 likes, while Qwen3.8-27B leads all models with 20,801 likes, signaling continued momentum for the Qwen family. Notably, the "Inkling-2-Mini" ecosystem fragments into numerous quantized and adapted variants, reflecting a strong trend toward efficient deployment. Meanwhile, niche but high-download models like Sulphur-3 and Ternary-Bonsai highlight growing interest in compact, low-bit architectures for resource-constrained environments.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 20,801 | 4,794,947 | A massive 27B parameter model leading the trending chart, supporting image-text-to-text and conversational tasks with Qwen3.5 architecture. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 1,535 | 3,035 | A transformers-based text-generation model tagged with "ergo," reflecting Amazon's ongoing research into efficient language modeling. |
| [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,336 | 1,105,896 | A base model finetuned from MiniMax-H3, gaining traction for its large download count despite modest likes, indicating strong community adoption. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 322 | 3,088 | A Granite-powered model for document understanding, bridging vision and language with a focus on text extraction and reasoning. |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 305 | 1,544 | A biology-focused text-generation model based on Gemma, targeting cellular and genomic analysis tasks. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,766 | 3,059,203 | The clear leader in image-to-video and text-to-video generation, capable of high-quality single-file diffusion pipelines. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 1,302 | 5,610 | An image-to-text model specialized in SVG vector graphic generation, representing Baidu's push into resolution-independent AI graphics. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 553 | 5,452 | A super-resolution diffusion model for enhancing image details, part of the Kandinsky family's multimodal toolkit. |
| [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,700 | 4,862,336 | A quantized, MOE-optimized variant of Inkling-2-Mini, enabling efficient local inference with mixed-precision support. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 3,882 | 286,752 | A conversational image-text-to-text model serving as the base for many downstream adaptations and quantizations. |

### 🔧 Specialized Models (code, math, medical, embeddings)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 452 | 3,488 | A text-to-image model from NVIDIA's Nemotron family, leveraging large-scale vision-language reasoning. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 284 | 3,636 | A compact multimodal embedding model for video-text and text-to-video retrieval, optimizing search over visual content. |
| [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,193 | 24,957 | A 3D human mesh recovery model integrating SAM and DINOv3, targeting pose estimation and avatar creation. |
| [facebook/sam3](https://huggingface.co/facebook/sam3) | facebook | 7,594 | 1,637,839 | The latest Segment Anything Model, expanding video and feature extraction capabilities beyond static images. |
| [inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | inclusionAI | 304 | 1,979 | A text-to-image model fine-tuned for design workflows, utilizing a MoE lite architecture for diverse concept generation. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)
| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,070 | 881,090 | A 27B parameter model quantized to 2-bit ternary weights, demonstrating extreme compression for local llm.cpp deployment. |
| [ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 455 | 230,289 | A specialized quantization of Inkling-2-Mini using GSQ and RCO techniques for mixed-precision efficiency. |
| [atomic-chat/Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,063 | 1,903,528 | An uncensored, LoRA-adapted GGUF version of Inkling-2-Mini, popular for unrestricted local chatbot use. |
| [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) | harness-hub | 163 | 623 | A pi-adapted fine-tune of Inkling-2-Mini using TRL and async-GRPO for advanced reinforcement fine-tuning experiments. |
| [sliderforthewin/Looped-Qwen3.8-27B](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) | sliderforthewin | 179 | 0 | An experimental looped-transformer variant of Qwen3.8, targeting Apple Silicon and vllm optimization research. |

## Ecosystem Signal
The December 3rd snapshot reveals a mature ecosystem balancing scale and efficiency. The Qwen family, led by Qwen3.8-27B, dominates in raw popularity, but the "Inkling-2-Mini" lineage exemplifies a surging trend toward quantized, specialized derivatives—seven variants appear in the top 30, many leveraging GGUF, GSQ, or MoE adaptations. This reflects a broader shift: while large proprietary models from NVIDIA and Amazon receive attention, the open-weight community is actively re-packaging them for local consumption via 2-bit ternary, GSQ, and AWQ formats. Notably, Sulphur-3 and Ternary-Bonsai amass hundreds of thousands of downloads with modest likes, suggesting users prioritize immediate usability and size over community endorsement. Multimodal generation (LTX-2.5, Unlimited-SVG) remains a bright spot, but the overall signal is one of consolidation around a few base architectures (Qwen, Llama, Mistral) being aggressively optimized for diverse hardware via the GGUF ecosystem.

## Worth Exploring
1. **Lightricks/LTX-2.5** — For anyone exploring local video generation, this model offers state-of-the-art image-to-video and text-to-video capabilities in a single-file diffusion pipeline that is surprisingly accessible compared to competing frameworks.
2. **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — A compelling case study in extreme quantization; this 27B model compressed to 2-bit ternary weights maintains surprising functionality, making it ideal for experimentation with low-bit llm.cpp setups.
3. **unsloth/Inkling-2-Mini-GGUF** — Represents the practical sweet spot of the current trend: a quantized, MOE-capable model that balances conversational capability with efficient deployment, serving as a robust entry point for developers wanting to run modern multimodal models on consumer hardware.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*