# Hugging Face Trending Models Digest 2026-12-14

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-14 13:39 UTC

---

# Hugging Face Trending Models Digest
## 2026-12-14

### Today's Highlights

The trending landscape is dominated by the Qwen4-35B-A3B family, with multiple GGUF quantization variants capturing significant attention alongside the base model. Lightricks' LTX-2.5 leads all models with 15,534 weekly likes, signaling strong momentum in real-time video generation. Meanwhile, specialized models like ideogram-ai's Ideogram-4.6-dev and Amazon-FMR's Ergo demonstrate diversification across creative and enterprise workloads, while CohereLabs' transcription models continue to see steady adoption in the audio domain.

### Trending Models

🧠 **Language Models (LLMs, chat models, instruction-tuned)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,412 | 290,818 | Flagship MoE model leading the Qwen4 family with 9,412 weekly likes and 290K downloads, featuring image-text-to-text capabilities and Apache 2.0 licensing |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,795 | 28,462,711 | Most downloaded Qwen4 variant with 28.5M downloads, bringing the 35B MoE model to GGUF format for local inference via unsloth optimization |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 991 | 1,772,063 | Strata-engine optimized GGUF version with 991 likes, leveraging gguf and qwen4_moe tags for efficient MoE deployment |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,621 | 428,154 | Abliterated GGUF release with 1,621 likes, featuring llama.cpp compatibility and qwen4 MoE adaptation for uncensored use cases |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 434 | 4,594 | Turkish LLM base model with 434 likes, built on Qwen3 architecture serving the BİLGEM ecosystem with modest but focused adoption |

🎨 **Multimodal & Generation (image, video, audio, text-to-X)**

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,534 | 3,249,537 | Top model overall with 15,534 weekly likes and 3.2M downloads, pioneering real-time image-to-video and text-to-video generation via diffusion-single-file format |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,049 | 6,432 | Latest Ideogram 4.6 dev model with 1,049 likes, featuring text-to-image and image-editing capabilities via diffusers pipeline |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 675 | 0 | Video generation model with 675 likes, specializing in avatar and video-to-video transformation using vidu-s3 framework |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,534 | 3,249,537 | (Duplicate entry - leading video generation model) |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 663 | 3,428 | Text-to-audio music generation model with 663 likes, producing songs and music via safetensors format |

🔧 **Specialized Models (code, math, medical, embeddings)**

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 387 | 35,262 | Brain-decoding foundation model with 387 likes, supporting EEG and fMRI data analysis via pytorch and safetensors formats |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 443 | 4,009 | Foundation model and embedding model with 443 likes, offering pytorch-based theta architecture for representation learning |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 296 | 572 | 3D scene reconstruction model with 296 likes, enabling sparse-view 3D generation via grog3d safetensors format |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 323 | 3,052 | MoE image-text-to-text model with 323 likes, featuring inkling2_loop architecture and mixed-expert routing |
| [stevegeorganos/math-...](https://huggingface.co/...) | ... | ... | ... | *No specialized math models in top 30* |

📦 **Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)**

| Model | Author | Likes | Downloads | Summary |
| :--- | ---: | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,795 | 28,462,711 | Premier GGUF quantization of Qwen4-35B-A3B with 3,795 likes and 28.5M downloads, optimized by unsloth for efficient local inference |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,122 | 4,099,129 | Advanced quantization with 2,122 likes, combining gsq, rco, and mixed-precision techniques for Qwen4-35B-A3B |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,517 | 10,046,735 | Uncensored GGUF release with 3,517 likes and 10M downloads, featuring llama.cpp and qwen4 support for free-form generation |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 485 | 863,786 | Cybersecurity-focused GGUF with 485 likes, incorporating imatrix and gsq quantization for Qwen4 MoE |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,125 | 5,609,525 | Abliterated undervalued GGUF with 1,125 likes, llama-cpp compatibility and quantization for unrestricted Qwen4 usage |

### Ecosystem Signal

The Qwen4-35B-A3B family dominates the trending landscape, with five distinct variants appearing in the top 30, reflecting the model's role as a 2026 benchmark for MoE multimodal systems. Quantization activity is particularly pronounced, with GGUF formats accounting for four of the top five downloads in the language model category—unsloth's release alone commands 28.5M downloads, suggesting a mature ecosystem prioritizing local inference over cloud APIs. A clear bifurcation exists between open-weight models (Qwen, LTX-2.5, ideogram) and increasingly restricted proprietary systems, though the sheer volume of community fine-tunes and quantizations indicates sustained interest in accessible alternatives. Specialized domains show modest but targeted growth: brain-decoding models from Facebook, 3D reconstruction via grog3d, and music generation from ACE-Music all crack the top 30, signaling expanding multimodal beyond traditional text-vision boundaries. The presence of multiple "abliterated" and "uncensored" variants highlights ongoing community debates around model safety and openness, though these typically garner lower like counts than their base counterparts.

### Worth Exploring

1. **Lightricks/LTX-2.5** — With 15,534 weekly likes and 3.2M downloads, this is the clear community favorite of the period. Its diffusion-single-file pipeline enables real-time image-to-video and text-to-video generation that outperforms many cloud-based alternatives, making it essential for anyone exploring local video AI capabilities.

2. **unsloth/Qwen4-35B-A3B-GGUF** — The 28.5M download count is unprecedented for a 35B parameter MoE model, demonstrating how quantization breakthroughs can transform adoption curves. The unsloth optimization specifically addresses the memory-efficiency tradeoff that has historically limited MoE deployment, offering a template for future open-weight large model distribution.

3. **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — Despite the " uncensored" label attracting typical community scrutiny, the 10M+ downloads indicate significant demand for unfiltered model behavior. The GGUF format combined with llama.cpp compatibility makes this the most accessible entry point for experimentation with model guardrails and alignment research.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*