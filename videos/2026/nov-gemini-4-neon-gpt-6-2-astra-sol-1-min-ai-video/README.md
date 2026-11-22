# 🚀 AI Weekly News – November 19, 2026
**Gemini 4 Neon vs GPT 6.2 Astra & Sol Drop! (+ 1-Min AI Video) — HUGE AI NEWS**

📅 Published: November 19, 2026  
🎥 Watch the full video here:  
[![Watch on YouTube](https://img.youtube.com/vi/hW93jeS8jVY/0.jpg)](https://youtu.be/hW93jeS8jVY)

---

## 🔥 Overview
The AI landscape accelerates into another packed week marked by head-to-head frontier model drops, breakthrough 1-minute coherent video rollouts, official 4K open-weights image generation, full-duplex conversational voice engines, and major strides in AI-driven genomics and tactile robotics. Google unveiled **Gemini 4 Neon**, delivering near-Carbon frontier reasoning at mid-tier pricing, while OpenAI countered with **GPT-6.2 Astra** and **GPT-6.2 Sol**, slashing token pricing while boosting computer-use and autonomous labor capabilities. Alibaba joined the frontier summit with **Qwen 4 Max** (2.4T MoE parameters). In creative media, MiniMax released the official open weights for **MiniMax H3-Image** with native 4K generation, Tencent launched **MovieRoll** for 1-minute continuous video generation, and ACE Studio's **ACE Music v1** took the #1 spot on vocal music leaderboards. In spatial AI and robotics, Apple released **Depth Pro 2** for video metric depth, Google DeepMind unveiled **AlphaGenome 2** to decode non-coding DNA, and Ant Group’s Robbyant launched **LingBot-Touch** to grant robots a generalized sense of touch.

Here’s the complete technical breakdown with verified source links and timestamps 👇

---

## 🧠 Frontier LLMs, Dual-Architecture Flagships & World Models
- **Gemini 4 Neon (Google)**: Google’s mid-tier foundation model positioned between Hydrogen and Carbon. Shares Carbon’s reasoning architecture with 1M context and adjustable thinking up to `xhigh`, but optimized for fast, token-efficient turnaround on complex repository refactoring, terminal coding, and tool-heavy agent loops at $3/M input and $15/M output.
- **GPT-6.2 Astra & GPT-6.2 Sol (OpenAI)**: OpenAI’s updated frontier dual-architecture. **GPT-6.2 Astra** ($8/M input, $40/M output, 1.05M context) is built for complex scientific discovery, autonomous computer use, and strict presentation/spreadsheet formatting. **GPT-6.2 Sol** ($2/M input, $10/M output) serves as the high-efficiency everyday model powering ChatGPT Work and Codex with substantially reduced output token consumption.
- **Qwen 4 Max (Alibaba)**: Alibaba’s next-generation sparse Mixture-of-Experts foundation model featuring 2.4 trillion total parameters (71B active per token) and a 1M token context window. Delivers frontier benchmarks in full-stack web development, tool calling, and autonomous coding with configurable thinking depth (`low`, `high`, `xhigh`).
- **PAN 2 (IFM / MBZUAI)**: An open-source general-purpose world action model under Apache 2.0. Generates up to 20-second physically consistent video simulations conditioned on an initial image, natural-language prompts, and explicit action commands, with native Hugging Face `diffusers` and ComfyUI support.
- 📖 [Introducing Gemini 4 Neon (Google)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- 📖 [Introducing GPT-6.2 Astra & Sol (OpenAI)](https://openai.com/index/introducing-gpt-6-2-astra-sol/)
- 📖 [Qwen 4 Max Announcement (Alibaba)](https://qwen.ai/blog?id=qwen4-max)
- 🤗 [PAN 2 on Hugging Face](https://huggingface.co/IFM/PAN2)

---

## 🎨 4K Diffusion, 1-Minute Video & AI Music Generation
- **MiniMax H3-Image**: The official open-weights release from MiniMax, unifying text-to-image synthesis and multi-image editing in a single checkpoint. Generates native 4K outputs (up to 16–20 MP) across 1:3 to 3:1 aspect ratios in under 10 seconds (6 steps), supporting up to 16 reference images for complex composition without external upscalers.
- **MovieRoll (Peking Univ, Tencent Hunyuan, HKUST)**: An open-source long-form video framework rolling out consistent 1-minute (30–60s) video sequences without scene degradation or quality decay, featuring 5-step distilled models and AnnealCFG sampling.
- **MPEG-Diffusion (UT Austin & Roblox)**: A mixed-resolution video generation framework that dynamically self-selects visually critical foreground regions for high-resolution processing while maintaining low-resolution backgrounds, achieving up to 4.8× generation speedups on Wan2.1 by computing only ~30% of tokens.
- **PixVid (Shuo Chen et al.)**: Direct pixel-space video diffusion that bypasses the traditional VAE bottleneck in models like Wan2.1-14B using a causal convolutional detailer head, enabling 2× higher resolution and sharply reduced control-to-screen latency for interactive video editing.
- **ACE Music v1**: ACE Studio’s state-of-the-art song-generation model capturing the #1 spot on the Artificial Analysis vocal music leaderboard. Generates full songs with lyrics, vocals, and instrumentation from text, hummed melodies, recorded audio, or on-screen keys with multitrack stem control.
- **In-Context Learning / IC-LoRA (NVIDIA NVlabs & Sana)**: Task-agnostic in-context generation paradigms for diffusion transformers that concatenate image tokens and leverage small LLM text encoders for few-shot style and object consistency.
- 📖 [MiniMax H3-Image Blog](https://www.minimax.io/blog/minimax-h3-image)
- 🔗 [MovieRoll Project Page](https://tencent-hunyuan.github.io/MovieRoll/)
- 🔗 [MPEG-Diffusion Project](https://dennismenn.github.io/mpeg-diffusion/)
- 🔗 [PixVid Project Page](https://chenshuo20.github.io/PixVid/)
- 🔗 [ACE Music Platform](https://acemusic.ai/acemusic-v1/)
- 🔗 [NVIDIA Sana In-Context Learning](https://nvlabs.github.io/Sana/Open-H3-Regenerate-2K/)

---

## 🧊 3D Reconstruction, Metric Depth & Spatial Graphics
- **Apple Depth Pro 2**: Apple's dense metric monocular depth estimation foundation model supporting both still images and temporally consistent video streams without flicker. Predicts absolute metric depth (in meters) and automated focal length without camera metadata across S (24M), B (97M), L (334M), and H+ (872M) model sizes.
- **Iris-Z (Speridlabs)**: A joint appearance and geometry model on FLUX.2 producing aligned RGB and metric depth maps simultaneously (RGBD, Image-to-Depth, Depth-to-Image) in Iris-Z-small (9.1B) and Iris-Z-big (32.2B) configurations.
- **UltraTex (SIGGRAPH Asia 2026)**: A cascaded multi-view framework generating production-ready physically based rendering (PBR) texture maps (albedo, metallic, roughness) for 3D meshes from a single image using VLM-guided material priors, integrated into Meshy AI.
- **Budget3D (BudgetAny)**: A compute-adaptive tokenization framework for image-to-3D generation, enabling a single model checkpoint (fine-tuned on Idol) to run at any user-defined token budget at inference time to trade off VRAM and speed.
- **Reshoot 4D**: An open-source ComfyUI workflow that reconstructs 4D Gaussian splats from monocular video, providing an interactive browser-based 4D camera editor to fly or keyframe new camera paths and re-render photorealistic video via LTX 2.3 and Wan.
- **SplatAnything (ZJU3DV)**: A feed-forward 3D Gaussian Splatting architecture utilizing Gaussian Spacing Normalization to generalize across arbitrary indoor, aerial, and street scene scales within InfiniSplat v3.
- 🔗 [Apple Depth Pro 2 Project](https://apple-aiml-research.github.io/ml-depth-pro-2/)
- 🔗 [Speridlabs Iris-Z Research](https://speridlabs.com/research/iris-z)
- 🔗 [UltraTex Project Page](https://ultratex.vercel.app/)
- 🔗 [Budget3D Project Page](https://budgetany.github.io/budget3d/)
- 🔗 [Reshoot 4D Project](https://itsmetamike.github.io/reshoot-4d/)
- 🔗 [SplatAnything Project](https://zju3dv.github.io/SplatAnything/)

---

## 🗣️ Full-Duplex Voice & Continuous Avatar Generation
- **Fish Audio Live 3**: A full-duplex conversational voice model with native turn-taking that continues listening while speaking, handling conversational interruptions and listener acknowledgements ("mm-hmm") with ultra-low 186 ms decision latency.
- **Haru-4B (higurashi-ai)**: An open-source full-duplex spoken dialogue model under Apache 2.0 built on Qwen3.5-4B. Operates at a native 7.5 Hz rate (~133 ms frames) using continuous speech tokenizers across 9 languages on consumer hardware with 12 GB VRAM.
- **LongCat-Video-Avatar 1.6 (Meituan)**: An open-source audio-driven human avatar video generator under MIT license, producing stable, drift-free talking-head and full-body avatar videos exceeding 10 minutes with DMD and OPSD LoRA acceleration.
- 🔗 [Fish Audio Live 3](https://fish.audio/live3/)
- 📖 [Haru-4B Documentation](https://www.higurashi.ai/haru4b/)
- 🔗 [LongCat-Video-Avatar 1.6 Page](https://meigen-ai.github.io/LongCat-Video-Avatar-1.6-Page/)

---

## 🧬 Biological Genomics, Tactile AI & Robotics Navigation
- **AlphaGenome 2 (Google DeepMind)**: Google DeepMind's conditional functional genomics foundation model. Analyzes 1M-letter DNA sequences conditioned on target cell types across 100M+ single-cell profiles to predict DNA methylation, gene expression, and chromatin accessibility, pinpointing causal disease mutations in non-coding DNA.
- **NovaAtom-Lite (Geodesic Intelligence)**: An all-atom biomolecular structure prediction model for complex assemblies (proteins, DNA, RNA, ligands), outperforming AlphaFold 3 on challenging antibody-antigen and protein-ligand interface predictions.
- **LingBot-Touch (Robbyant / Ant Group)**: An open-source tactile foundation model (JEPA + Haptic Transformer) pretrained on 4,983 hours of touch data (1.33 billion frames) to unify piezoresistive, magnetic, and visuotactile sensors for robotic dexterous hands.
- **Flash ALOHA (John Yao et al.)**: An open-source bimanual robotics learning framework achieving near-human-speed manipulation from just 50 kinesthetic demonstrations per task with lightweight trajectory smoothing.
- **ACCORD (BE2R Lab, ITMO)**: An open-source framework for universal online metric localization and dense 3D mapping from a single camera and IMU for real-time mobile and humanoid robot navigation.
- 📖 [Google DeepMind AlphaGenome 2](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/)
- 📖 [NovaAtom-Lite Announcement](https://www.geodesiclab.com/news/introducing-novaatom-lite)
- 📖 [LingBot-Touch Technology](https://technology.robbyant.com/lingbot-touch)
- 🔗 [Flash ALOHA Project Page](https://johnyao93.github.io/flash-aloha/)
- 🔗 [ACCORD Project Page](https://be2rlab.github.io/accord-website/)

---

## 🚀 Wrap Up
This week highlights intense competition and rapid convergence across frontier models, generative media, and physical sciences:
- **Google vs. OpenAI Price/Performance War**: Gemini 4 Neon and GPT-6.2 Sol dramatically compress token costs for agentic reasoning while Astra and Carbon push boundary benchmarks.
- **1-Minute Coherent Video**: MovieRoll and MPEG-Diffusion show that video models are conquering long-term drift and computational bottlenecks through adaptive resolution and rolling generation.
- **Decoding Non-Coding Biology**: AlphaGenome 2 and NovaAtom-Lite illustrate how AI is unlocking the regulatory mechanisms of the 98% non-coding genome and complex molecular interfaces.
- **Full-Duplex Conversational Reality**: Live 3 and Haru-4B signal the end of clunky turn-taking voice bots in favor of continuous, interruption-aware speech.

👉 Which release are you most excited to explore — Gemini 4 Neon, GPT-6.2 Astra & Sol, MiniMax H3-Image, or MovieRoll?

💬 Drop your thoughts in the video comments:
[Watch the full video on YouTube](https://youtu.be/hW93jeS8jVY)

---

## 🔗 Follow & Support
- 🐦 Twitter/X: [@airesearch_ai](https://x.com/airesearch_ai)  
- ☕ Support: [Ko-fi](https://ko-fi.com/airesearchs)  
- 🎥 Subscribe for more: [AI Research YouTube](https://www.youtube.com/@ReSearchAIs)

---

#AI #AINews #Gemini4Neon #GPT62 #MiniMaxH3 #MovieRoll #AppleDepthPro #AlphaGenome2 #Qwen4Max #Robotics #OpenSourceAI

👉 Browse all past episodes here: [AI Weekly News Archive](../../..)
