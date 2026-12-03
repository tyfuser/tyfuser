# Yifan Tang (唐一帆)

**M.S. in Computer Science @ Institute of Computing Technology, Chinese Academy of Sciences (ICT, CAS)**  
B.Eng. @ BUPT · Visiting Research @ NTU · Ex-AI Infra Intern @ Hygon Information · Gold Medal @ World Robot Games (Tsinghua CVAiLab)

**Focus:** `AI Infra & LLM Inference` · `Heterogeneous Kernels (CUDA / HIP / ROCm)` · `Multi-Agent & RAG` · `Embodied AI Systems`

[![Email](https://img.shields.io/badge/Email-yifant584%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white)](mailto:yifant584@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-tyfuser-1f2937?style=flat-square&logo=github&logoColor=white)](https://github.com/tyfuser)
[![Location](https://img.shields.io/badge/Location-Beijing%2C%20China-1f2937?style=flat-square)](#)

---

### Featured End-to-End Full-Stack Product

<table>
  <tr>
    <td width="100%" valign="top">
      <h3><a href="https://github.com/tyfuser/citelens">CiteLens</a> · Local NotebookLM &amp; Verifiable PDF Research Workspace</h3>
      <p><b>Drop any PDF research paper → ask questions with real-time streaming answers → click any <code>[p.X · #Y]</code> citation to jump straight to the exact page &amp; glowing bounding-box highlight on the original PDF.</b></p>
      <ul>
        <li><b>Modern Full-Stack:</b> <code>React 19 + TypeScript + Tailwind v4 + PDF.js</code> 3-pane workspace (HiDPI Fit-Width viewer, lazy rendering, Light/Dark theme, 3D-flip Study Flashcards) + <code>FastAPI + SQLite FTS5 + PyMuPDF</code> 2-column spatial bbox parser + <code>BAAI/bge-small-en-v1.5</code> hybrid RRF retrieval</li>
        <li><b>Claim-Level Verification &amp; Privacy:</b> Audits every sentence for missing/mismatched page citations, fabricated statistics, and polarity flips; runs 100% offline or connects to <b>OpenAI / DeepSeek / Ollama / local <code>paged-infer</code></b> via <code>docker compose up</code></li>
      </ul>
      <p><a href="https://github.com/tyfuser/citelens"><b>Explore CiteLens (Docker &amp; Source) →</b></a> · <a href="https://tyfuser.github.io/shelf-agent-3d/"><b>Interactive 3D Robot Sandbox (shelf-agent-3d) →</b></a></p>
    </td>
  </tr>
</table>

---

### Flagship Open-Source Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/tyfuser/paged-infer">paged-infer</a> · AI Infra Core</h3>
      <p><b>From-scratch C++17 / CUDA / HIP / ARM NEON LLM inference engine</b> with real <code>Qwen2.5-0.5B-Instruct</code> weights, Paged KV Cache, Automatic Prefix Caching, and OpenAI SSE streaming.</p>
      <ul>
        <li><b>NVIDIA A800 Cold-L2 v5 GQA+Split-KV:</b> <code>57.7 us</code> (B=1, S=2048), <code>736.0 GB/s</code> (B=64, S=4096)</li>
        <li><b>Apple Silicon CPU:</b> <code>79.9 tok/s</code> Q8_0 (<code>0.9998</code> CosSim), <code>74.2 tok/s</code> mixed Q4_0, <code>2.77x</code> real APC TTFT speedup</li>
      </ul>
      <p><a href="https://github.com/tyfuser/paged-infer"><img src="https://raw.githubusercontent.com/tyfuser/paged-infer/main/docs/bench_chart.png" alt="paged-infer benchmarks" width="100%"/></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/tyfuser/wave64-audit">wave64-audit</a> · GPU Tooling, KV &amp; 8×A800</h3>
      <p><b>Zero-dep CUDA Warp-32 → ROCm / Hygon DCU Wavefront-64 static linter</b> (11 rules <code>W64-001..011</code>, SARIF v2.1.0, GitHub Action, workspace-scoped MCP server) + live browser debugger.</p>
      <ul>
        <li><b><a href="https://github.com/tyfuser/wave64-audit">wave64-audit</a>:</b> Catches 32-bit shuffle masks, missing <code>offset=32</code> reductions, ballot truncation &amp; unguarded PTX · <a href="https://tyfuser.github.io/wave64-audit/"><b>Live wave64-sim →</b></a></li>
        <li><b><a href="https://github.com/tyfuser/kvtop">kvtop</a> (<code>prefix-xray</code> + <code>proxy</code>):</b> <code>nvtop</code> &amp; HTTP proxy for vLLM V1, SGLang &amp; <code>paged-infer</code> KV fragmentation &amp; 1-token prefix misses · <a href="https://tyfuser.github.io/kvtop/"><b>Live 60 FPS Playground →</b></a></li>
        <li><b><a href="https://github.com/tyfuser/a800-ep-xray">a800-ep-xray</a>:</b> 8×A800 (400 GB/s NV8) Fabric Doctor &amp; MoE EP8/TP8 Zipf straggler simulator with real A800 topology &amp; CUDA P2P probe · <a href="https://tyfuser.github.io/a800-ep-xray/"><b>Live 8-GPU Explorer →</b></a></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/tyfuser/edge-trt-pipeline">edge-trt-pipeline</a> · Embodied Real-Time C++17</h3>
      <p><b>3-stage zero-copy async edge inference &amp; control pipeline</b> with wait-free seqlock lease authority, command-space-aware fail-safe E-Stop + watchdog, and <code>DropOldest</code> backpressure.</p>
      <ul>
        <li><b>Lock-Free SPSC Ring:</b> <code>274.4 M ops/s</code>, <code>102x</code> lower p99 vs 0-alloc mutex ring; <code>71.1 M auth/s</code> under live contention; ASan + UBSan + TSan CI verified</li>
        <li><b>Interactive Replay:</b> <a href="https://tyfuser.github.io/edge-trt-pipeline/"><b>Launch Live Control &amp; E-Stop Visualizer →</b></a></li>
      </ul>
      <p><a href="https://github.com/tyfuser/edge-trt-pipeline"><img src="https://raw.githubusercontent.com/tyfuser/edge-trt-pipeline/main/docs/latency_chart.png" alt="edge-trt-pipeline latency" width="100%"/></a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/tyfuser/hybrid-rag-agent">hybrid-rag-agent</a> · Multi-Agent &amp; RAG</h3>
      <p><b>4-stage Multi-Agent + Hybrid RAG (BM25 + Pure-PyTorch BGE + Rerank)</b> with bounded Tool-Calling circuit-breakers and lexical + citation grounding verification.</p>
      <ul>
        <li><b>BEIR SciFact (5,183 abstracts):</b> <code>83.7% Recall@10</code> / <code>0.6980 NDCG@10</code> (<code>hybrid_rerank</code>), <code>0.7022</code> dense BGE-small, <code>78.7% Recall@5</code> (<code>hybrid</code>)</li>
        <li><b>Safety:</b> Non-starving per-tool concurrency permits + SSE abstention on unverified claims</li>
      </ul>
      <p><a href="https://github.com/tyfuser/hybrid-rag-agent"><img src="https://raw.githubusercontent.com/tyfuser/hybrid-rag-agent/main/docs/scifact_ablation.png" alt="hybrid-rag-agent BEIR SciFact ablation" width="100%"/></a></p>
    </td>
  </tr>
</table>

<details>
<summary><b>More Projects (inference-trace · CharacterChat · ChatNote-Web)</b></summary>

| Project | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **[inference-trace](https://github.com/tyfuser/inference-trace)** | AI Infra / Profiling | `llama.cpp` · `Node.js` · `Docker` | Streaming LLM inference profiler with real request traces & concurrency SLA benchmarks · [Live Demo](https://tyfuser.github.io/inference-trace/) |
| **[CharacterChat](https://github.com/tyfuser/CharacterChat)** | AI Full-Stack | `Python` · `FastAPI` · `React` · `TS` | Multi-Agent conversation & autonomous group discussion platform with Docker Compose & CI |
| **[ChatNote-Web](https://github.com/tyfuser/ChatNote-Web)** | AI Full-Stack / RAG | `TypeScript` · `React` · `RAG` | Citation-grounded AI knowledge base with SM-2 spaced repetition flashcards & extension sync |

</details>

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

### Technical Stack & Honors

- **Systems & AI Infra:** `C / C++17` · `Python` · `CUDA` · `HIP / ROCm` · `ARM NEON` · `vLLM` · `SGLang` · `llama.cpp` · `TensorRT` · `ONNX Runtime` · `Linux` · `gdb / rocgdb` · `Docker`
- **LLM, Agents & Robotics:** `PyTorch` · `LoRA / SFT / DPO` · `Multi-Agent & MCP` · `Hybrid RAG` · `FastAPI` · `TypeScript / React` · `ROS / ROS2` · `3D Vision / SLAM`
- **Honors:** **Gold Medal** (World Robot Games, Tsinghua CVAiLab) · **Gold Medal (¥20k+)** (RayNeo AR Agent Competition) · **Best Practice Award (¥20k+)** (IntuitionX Hackathon) · **Meritorious Winner** (MCM/ICM) · **First-Class Scholarship** (BUPT → Direct Admission to ICT, CAS)

*Open to **AI Infra / AI Full-Stack / Algorithm & Agent** internship opportunities (3–6 months, Beijing or remote). Reach out via [yifant584@gmail.com](mailto:yifant584@gmail.com).*
