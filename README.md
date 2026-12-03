# Yifan Tang (唐一帆)

**M.S. in Computer Science @ Institute of Computing Technology, Chinese Academy of Sciences (ICT, CAS)**  
B.Eng. @ Beijing University of Posts and Telecommunications (BUPT) · Visiting Research @ Nanyang Technological University (NTU)

**Focus:** `AI Infra & LLM Inference` · `Heterogeneous Kernels (HIP/ROCm)` · `Multi-Agent & AI Full-Stack` · `Embodied AI Systems`

[![Email](https://img.shields.io/badge/Email-yifant584%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white)](mailto:yifant584@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-tyfuser-1f2937?style=flat-square&logo=github&logoColor=white)](https://github.com/tyfuser)
[![Location](https://img.shields.io/badge/Location-Beijing%2C%20China-1f2937?style=flat-square)](#)

---

### Selected Experience

| Role & Organization | Period | Focus & Impact |
| :--- | :---: | :--- |
| **AI Infra Intern** · Hygon Information (海光信息) | 2025.10 – 2026.04 | Adapted **vLLM / SGLang** to Hygon DCU (ROCm/HIP) for **DeepSeek / Qwen-MoE**; ported & tuned **FlashAttention / PagedAttention / MoE / GEMM** kernels (Wavefront 64); resolved KV Cache OOM, RCCL deadlocks & C++/Python Core Dumps. |
| **Core Developer** · Mimir Client (DSH Architecture) | 2026.08 – Present | Built streaming Agent interaction pipeline (event-stream incremental rendering, abort, multi-turn state sync) and standardized **Tool Calling / Plugin** bridge with validation, timeout circuit-breaking, and fallback. |
| **Core Member (Gold Medal)** · Tsinghua CVAiLab | 2026.05 – 2026.09 | Designed end-to-end 3D vision/SLAM + C++/ROS manipulation pipeline & **ONNX/TensorRT** asynchronous edge inference for wheeled humanoid book organization; won **Gold Medal** at the World Robot Games. |
| **Tech Lead** · Beijing Zhiyuan Wujie Tech | 2025.03 – 2025.09 | Led 0→1 cloud-edge embodied AI teleoperation & autonomy platform (C/C++, ROS, lease-based multi-client control mutex, Jetson/Orin TensorRT deployment, Docker/OTA toolchain). |
| **Algorithm & Systems Researcher** · PUMCH (北京协和医院) | 2024.04 – 2025.02 | Fine-tuned **Qwen-VL / LLaVA-Med** (LoRA/SFT + DPO) on clinical CT/MRI datasets; built 4-stage **Multi-Agent + Hybrid RAG** (BM25 + Dense + Rerank) with Tool Calling to specialized segmentation models. |

---

### Featured Open-Source Projects

| Project | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **[paged-infer](https://github.com/tyfuser/paged-infer)** | **AI Infra (Core)** | `C++17` · `CUDA/HIP` · `NEON` · `Python` | From-scratch LLM inference engine: strict Cold-L2 **GQA-Grouped + Split-KV** PagedAttention v5 on **NVIDIA A800** (**57.7 us** B=1 S=2048, **736.0 GB/s** B=64 S=4096) + real **`Qwen2.5-0.5B-Instruct`** C++17/NEON CPU (**79.9 tok/s** Q8_0, **74.2 tok/s** mixed-precision Q4_0, **2.77x** APC TTFT speedup, CLI, OpenAI SSE & `/metrics`). |
| **[wave64-audit](https://github.com/tyfuser/wave64-audit)** | **GPU Tooling / ROCm** | `Python` · `CUDA/HIP` · `SARIF` · `CI` | Zero-dependency static linter + GitHub Action catching 8 silent **CUDA Warp-32 → ROCm/Hygon DCU Wavefront-64** kernel bugs (`W64-001`..`W64-008`, SARIF v2.1.0), paired with an interactive browser visualizer. · [**Live Playground (`wave64-sim`)**](https://tyfuser.github.io/wave64-audit/) |
| **[hybrid-rag-agent](https://github.com/tyfuser/hybrid-rag-agent)** | **Multi-Agent / RAG** | `Python` · `PyTorch` · `BM25` · `BGE` | 4-stage Multi-Agent + Hybrid RAG benchmarked on **BEIR SciFact (5,183 biomedical abstracts)** with pure-PyTorch **`BAAI/bge-small-en-v1.5`** (`hybrid_rerank`: **83.7% Recall@10 / 0.6980 NDCG@10**; `hybrid`: **78.7% Recall@5** vs 76.7% pure BGE-small), bounded Tool-Calling circuit-breakers, citation ID audit & SSE. |
| **[edge-trt-pipeline](https://github.com/tyfuser/edge-trt-pipeline)** | **Embodied / C++ Systems** | `C++17` · `Lock-Free` · `Real-Time` | 3-stage zero-copy async edge inference & control pipeline: cache-line-aligned lock-free SPSC (**318.3 M ops/s**, **79x lower p99** vs `std::mutex`), lease-based multi-client control mutex with latching E-Stop (**33.8 M auth/s**), and `DropOldest` backpressure (**9.5x lower p99** under 120 FPS overload). |
| **[inference-trace](https://github.com/tyfuser/inference-trace)** | **AI Infra / Profiling** | `llama.cpp` · `Node.js` · `Docker` | Streaming LLM inference profiler with real request traces, concurrency comparisons (TTFT p95, throughput, SLA pass rate), and reproducible benchmarks. · [Live Demo](https://tyfuser.github.io/inference-trace/) |
| **[CharacterChat](https://github.com/tyfuser/CharacterChat)** | **AI Full-Stack** | `Python` · `FastAPI` · `React` · `TS` | Multi-Agent conversation & autonomous group discussion system with Docker Compose deployment, API test suite, and GitHub Actions CI. |
| **[ChatNote-Web](https://github.com/tyfuser/ChatNote-Web)** | **AI Full-Stack / RAG** | `TypeScript` · `React` · `RAG` | AI knowledge base & companion web platform with citation-grounded RAG Q&A, SM-2 spaced repetition flashcards, OAuth, and extension sync. |

---

### Technical Stack

- **Systems & AI Infra:** `C / C++` · `Python` · `CUDA` · `HIP / ROCm` · `ARM NEON` · `vLLM` · `SGLang` · `llama.cpp` · `TensorRT` · `ONNX Runtime` · `Linux` · `gdb / rocgdb` · `Docker`
- **LLM & Multi-Agent:** `PyTorch` · `LoRA / SFT / DPO` · `Qwen-VL` · `Multi-Agent Orchestration` · `Hybrid RAG` · `Tool Calling` · `FastAPI`
- **Client, Web & Robotics:** `TypeScript` · `React` · `ROS / ROS2` · `3D Vision / SLAM` · `WebGL / Three.js`

---

### Honors & Awards

- **Gold Medal** — World Robot Games (Wheeled Humanoid Book Organization, Tsinghua CVAiLab)
- **Gold Medal (¥20,000+)** — RayNeo AR Smart Glasses Agent Competition
- **Best Practice Award (¥20,000+)** — IntuitionX Hackathon
- **Meritorious Winner (M Award)** — MCM/ICM Mathematical Contest in Modeling
- **First-Class Scholarship** — Beijing University of Posts and Telecommunications (Direct Admission to ICT, CAS)

---

*Open to **AI Infra / AI Full-Stack / Algorithm & Agent** internship opportunities (3–6 months, Beijing or remote). Feel free to reach out via [yifant584@gmail.com](mailto:yifant584@gmail.com).*
