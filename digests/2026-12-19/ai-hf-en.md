# Hugging Face Trending Models Digest 2026-12-19

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-19 04:48 UTC

---

# Hugging Face Trending Models Digest (2026-12-19)

## Today's Highlights

The trending leaderboard is currently dominated by the newly released **Qwen4-35B-A3B** family, with multiple variants from Qwen, unsloth, and ISTA-DASLab occupying the top spots for weekly likes. This signals a strong momentum for MoE (Mixture-of-Experts) architectures in the open-weight community. Concurrently, **DeepSeek-V4.1-Flash-1214** continues its ascent, now accompanied by a growing ecosystem of GGUF quantizations and uncensored variants, reflecting user demand for accessible, high-performance inference. In the generative space, **LTX-2.5** remains a powerhouse for image-to-video, while **ACE-Music-V1-Flash** showcases the expanding capabilities of audio generation models.

## Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,609 | 403,520 | A flagship Mixture-of-Experts model leading the trending chart with over 10k weekly likes; it stands out for its robust image-to-text capabilities and Apache 2.0 licensing, making it a versatile choice for diverse AI applications. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,339 | 36,286,946 | The most downloaded model in the top 30, leveraging the unsloth optimization framework to deliver Qwen4-MoE efficiency; it is trending due to its massive download count, highlighting the community's focus on quantized, high-throughput inference. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,508 | 6,081 | A unique hybrid preview model combining a 95B parameter base with a 7B active parameter set; it trends for its conversational image-to-text pipeline and multilingual support (en/fr), representing Mistral's push into efficient MoE deployments. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,289 | 14,535,156 | A community-driven uncensored GGUF port of Qwen4 that has quickly gained significant traction; it trends due to its massive download velocity, catering to users seeking unrestricted model behavior. |
| [Qwen/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 616 | 6,131 | While labeled DeepSeek, this entry represents the broader uncensored trend; it trends for providing a transparent, unrestricted text-generation alternative to flagship models. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,242 | 3,367,235 | The clear leader in multimodal generation this week, specializing in high-quality image-to-video and text-to-video diffusion; it trends due to its exceptional like count and massive download numbers, solidifying Lightricks' position in video AI. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,155 | 9,944 | A specialized text-to-audio and song-generation model that has seen a steady rise in popularity; it trends for expanding the creative horizons of open-weight audio models beyond standard TTS. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 443 | 0 | An innovative image-to-3D pipeline utilizing Gaussian Splatting; it trends for bridging the gap between 2D imagery and 3D asset generation, though it currently has zero downloads, indicating early-stage exploration. |
| [Comfy-Org/Direct3D-v3](https://huggingface.co/Comfy-Org/Direct3D-v3) | Comfy-Org | 359 | 62,918 | A ComfyUI-integrated image-to-3D model that has gained steady traction; it trends for providing a user-friendly workflow for 3D content creation within the popular ComfyUI ecosystem. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 724 | 6,181 | A Swift-tuned variant of Qwen4-35B-A3B focusing on instruction following; it trends as a specialized refinement of the leading MoE model for specific conversational tasks. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 482 | 378,110 | A distilled, coding-focused GGUF variant of Qwen4-35B-A3B; it trends for its targeted fine-tuning on the Fable-5 dataset, appealing to developers looking for efficient code-generation setups. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,561 | 8,330,856 | An "abliterated" (uncensored/unedited) GGUF version of Qwen4; it trends for its high download count, representing a popular community path for removing safety guardrails in open-weight models. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 334 | 3 | A smaller, conversational MoE model; it trends minimally, likely due to its niche niche status or recent release, with negligible download activity. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 508 | 147,378 | A ternary-compressed, 6GB model designed for conversational tool-use; it trends for its extreme parameter efficiency and unique ternary quantization approach. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | --- | ---: | ---: | :--- |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,488 | 5,775,642 | A highly specialized quantization of Qwen4 using GSQ and RCO techniques; it trends for pushing the boundaries of mixed-precision inference on consumer hardware. |
| [Uns/or DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 446 | 1,274,213 | The GGUF quantization of the DeepSeek-V4.1 flash model; it trends as the unsloth-optimized port makes the powerful DeepSeek V4.1 accessible for local llama.cpp users. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 546 | 357,581 | A quantized, uncensored version of DeepSeek V4.1; it trends for combining the popular DeepSeek architecture with extreme quantization (GSQ/RCO) and removed restrictions. |

## Ecosystem Signal

The current Hugging Face trending data reveals a definitive shift toward **Mixture-of-Experts (MoE) architectures**, specifically the Qwen4 and DeepSeek V4.1 families, as the primary driver of community engagement. Qwen4-35B-A3B variants alone occupy multiple top positions, indicating that the research community and power users are heavily investing in MoE efficiency and scalability. There is a parallel, vigorous trend in **quantization and fine-tuning**, with GGUF formats dominating the download charts—specifically unsloth and AtomicChat ports—which suggests a maturing ecosystem where the primary bottleneck has shifted from model availability to efficient local inference. Furthermore, the steady presence of **uncensored and "abliterated" variants** highlights an ongoing, vigorous debate within the community regarding model safety, openness, and the trade-offs between utility and compliance. Finally, generative modalities beyond text are gaining traction, with **LTX-2.5** for video and **ACE-Music** for audio representing the expanding frontier of open-weight creative AI.

## Worth Exploring

1.  **Qwen/Qwen4-35B-A3B**: This model is the quintessential choice for anyone wanting to explore the latest in Mixture-of-Experts technology. With over 10,000 weekly likes and nearly 404k downloads, it represents the current state-of-the-art balance of performance and open licensing. It is particularly worth studying for its image-to-text pipeline and the ecosystem of quantized ports (like the unsloth GGUF version) that make it viable on consumer hardware.
2.  **Lightricks/LTX-2.5**: For researchers or developers interested in video generation, this is the most trending and proven model on the platform. Its high like count and massive download volume demonstrate real-world utility and community adoption. It is a prime example of how diffusion models are becoming accessible for dynamic content creation, moving beyond static images.
3.  **unsloth/Qwen4-35B-A3B-GGUF**: This specific quantization is worth trying if you have limited VRAM but want the power of a 35B parameter MoE model. The unsloth framework is renowned for optimization, and this GGUF port breaks down the massive model into manageable sizes without severe performance loss, making it a practical entry point for local AI experimentation.

---
*This digest is auto-generated by [agents-radar](https://github.com/datnguyenquy94/news-radar).*