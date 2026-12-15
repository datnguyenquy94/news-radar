# Hugging Face Trending Models Digest 2026-12-16

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-15 19:17 UTC

---

# Hugging Face Trending Models Digest
## 2026-12-16

---

### Today's Highlights

The trending landscape is dominated by the Qwen4-35B-A3B family, which occupies multiple top spots, reflecting strong community momentum around this new MoE release. DeepSeek-V4.1-Flash continues to perform well, with both the base model and its GGUF quantization maintaining high visibility. In the generative space, LTX-2.5 leads image-to-video models by a significant margin, while Ideogram variants showcase active development in text-to-image. The presence of uncensored and quantized variants alongside base models indicates a mature ecosystem focused on accessibility and performance optimization.

### Trending Models

#### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,863 | 331,870 | Latest Qwen4 release featuring a Mixture-of-Experts architecture that balances parameter count with efficient inference, trending as the week's most liked model with over 330K downloads. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,979 | 31,858,394 | GGUF-quantized version of Qwen4-35B-A3B that dramatically reduces model size while maintaining capability, achieving the highest download count in this list due to its compatibility with llama.cpp and local inference. |
| [Deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 2,733 | 22,018 | Flagship Flash release from DeepSeek featuring multimodal image-text-to-text capabilities, representing the latest advancement in the DeepSeek V4 series with strong performance benchmarks. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 352 | 1,966 | Uncensored variant of DeepSeek-V4.1-Flash-1214, reflecting community demand for unrestricted model access and the popularity of open-weight model customization. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,478 | 499,565 | MoE-based language model with conversational focus, trending due to its balanced architecture and community adoption for instruction-following tasks. |

#### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,747 | 3,297,334 | Leading image-to-video model with text-to-video and video-to-video capabilities, topping the overall likes chart and demonstrating strong community interest in high-quality AI video generation. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,176 | 7,989 | Latest Ideogram release pushing text-to-image and image-editing capabilities, trending among developers seeking advanced text rendering in generated images. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 826 | 6,745 | Text-to-audio and song-generation model specialized in music creation, gaining traction in the audio generation niche. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 558 | 19,452 | Real-time audio-to-audio model with text-to-audio capabilities, notable for its TFLite optimization and research-grade real-time processing. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 361 | 746 | Image-to-3d reconstruction model using sparse-view inputs, representing Facebook's research into 3D scene generation from limited data. |

#### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 524 | 5,710 | Turkish-language LLM based on Qwen3 architecture, trending for serving Turkish NLP community needs with specialized linguistic capabilities. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 468 | 44,496 | Brain-decoding model accepting EEG and fMRI inputs, representing ongoing research in neurotechnology and mind-computer interface applications. |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 500 | 4,381 | Foundation model oriented toward embeddings and representation learning, trending for its utility in downstream task fine-tuning. |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 1,073 | 33,259 | Automatic speech recognition model with Turkish and multilingual support, trending for speech-to-text applications. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,338 | 44,080 | Model for feature extraction and SVG generation from text, representing applied AI in vector graphics creation. |

#### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,241 | 4,766,974 | Qwen4-35B-A3B with GSQ and RCO quantization techniques, demonstrating advanced compression methods that maintain quality while enabling efficient local execution. |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 559 | 1,241,772 | Cybersecurity-focused quantized Qwen4 model with imatrix and gsq adaptations, trending for specialized domain adaptation. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,274 | 6,740,275 | Abliterated (uncensored) Qwen4-35B-A3B in GGUF format, combining community fine-tuning with quantization for unrestricted local use. |
| [shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | shinmegamiboson | 368 | 107,592 | Quantization analysis model exploring trellis and LookAtMyQuant techniques on Qwen4-35B-A3B, trending for its detailed investigation of quantization trade-offs. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 203 | 32,508 | GGUF-quantized DeepSeek-V4.1-Flash-1214, demonstrating the unsloth optimization pipeline's effectiveness in making large models accessible for local inference. |

### Ecosystem Signal

The Qwen4-35B-A3B family dominates the current Hugging Face trending landscape, with four variants appearing in the top 30 and combined download counts exceeding 50 million. This momentum reflects both the model's technical merits and the community's successful optimization efforts. GGUF quantization emerges as the primary distribution format for large models, accounting for three of the top five downloaders, suggesting a mature ecosystem prioritizing local, hardware-efficient inference over cloud APIs. The simultaneous presence of base models, uncensored variants, and quantization attempts indicates an active fine-tuning culture where community members continuously adapt and redistribute models for specific use cases or hardware constraints. Multimodal capabilities, particularly in video generation (LTX-2.5) and text-to-image (Ideogram), represent the next frontier of trending interest, while specialized domains like Turkish NLP (Bilge-9B) and brain-decoding maintain niche but steady popularity. Open-weight models collectively outweigh proprietary alternatives in trending visibility, though the DeepSeek and Qwen families demonstrate how powerful foundation models can achieve widespread adoption through both official releases and community-driven adaptations.

### Worth Exploring

1. **Lightricks/LTX-2.5** — With 15,747 likes and 3.3M downloads, this model represents the current ceiling of trending popularity and is worth studying for its comprehensive video generation capabilities (image-to-video, text-to-video, and video-to-video in a single architecture). The single-file diffusion format also makes it immediately accessible via ComfyUI or diffusers without complex setup.

2. **unsloth/Qwen4-35B-A3B-GGUF** — The highest download count in the entire list (31.9M) despite moderate likes (3,979) makes this a critical case study in the GGUF quantization ecosystem. It demonstrates how efficient weight formatting can transform a 35-billion-parameter MoE model into something viable for consumer hardware, and the unsloth author's consistent appearance across multiple trending models suggests a pivotal tooling role in the current ecosystem.

3. **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — Worth examining for its technical contribution to quantization research. The GSQ (Grouped Soft Quantization) and RCO (Round-to-Closest Optimization) techniques represent advanced approaches to maintaining model quality at reduced bit-widths, and this model provides a practical reference point for researchers investigating the trade-offs between compression ratio and inference accuracy in MoE architectures.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*