# Yifan Tang · 唐一帆

M.S. student at ICT, Chinese Academy of Sciences. I work on **LLM inference infrastructure**: paged KV caches, attention kernels, and porting CUDA code to AMD ROCm / Hygon DCU (Wavefront-64).

Previously AI Infra intern at **Hygon**, adapting vLLM / SGLang to Hygon DCU for DeepSeek and Qwen-MoE.

📫 [yifant584@gmail.com](mailto:yifant584@gmail.com) · Beijing · Open to AI Infra internships (3–6 months)

---

### Projects

**[paged-infer](https://github.com/tyfuser/paged-infer)**: an LLM inference engine written from scratch in C++17, with a paged KV cache, automatic prefix caching, and OpenAI-compatible streaming.
- Runs real Qwen2.5-0.5B weights end to end on CPU: 79.9 tok/s at Q8_0 on Apple Silicon, with prefix caching cutting time-to-first-token by 2.77×.
- Standalone CUDA PagedAttention kernel (GQA + Split-KV) on A800: 57.7 µs at batch 1 / 2K tokens, and up to 736 GB/s, 36% of peak HBM bandwidth (cold L2). Closing that gap is ongoing work.

**[wave64-audit](https://github.com/tyfuser/wave64-audit)**: a static linter for bugs that appear when CUDA kernels written for 32-thread warps run on 64-wide ROCm / DCU wavefronts, such as 32-bit shuffle masks, reductions missing the `offset=32` step, and truncated ballots. It has 11 rules, SARIF output and a GitHub Action. [Live simulator →](https://tyfuser.github.io/wave64-audit/)

**[kvscope](https://github.com/tyfuser/kvscope)**: like `nvtop`, but for the KV cache of vLLM / SGLang servers. It shows KV usage per engine, preemptions, prefix-cache hits, KV offload and PD transfer, and `prefix-xray` points to the exact place where a timestamp or reordered JSON silently breaks prefix caching. Tested against real vLLM and SGLang on A800.

<details>
<summary>More</summary>

- [edge-trt-pipeline](https://github.com/tyfuser/edge-trt-pipeline): lock-free C++17 edge inference and robot control pipeline (SPSC ring at 274M ops/s, CI with ASan / UBSan / TSan)
- [hybrid-rag-agent](https://github.com/tyfuser/hybrid-rag-agent): multi-agent hybrid RAG evaluated on BEIR SciFact (Recall@10 83.7%, NDCG@10 0.698)
- [skillforge](https://github.com/tyfuser/skillforge): NeurIPS 2026 SkillRL workbench that distills agent success/failure traces into AAIF `SKILL.md` playbooks with A/B evals, recursive unified-diff evolution, and MCP
- [citelens](https://github.com/tyfuser/citelens): local PDF Q&A and multi-hop deep research where every citation jumps to the exact highlighted region of the page
- [a800-ep-xray](https://github.com/tyfuser/a800-ep-xray): 8×A800 NVLink topology probe and MoE expert-parallel straggler simulator

</details>

---

### Experience

- **Hygon Information**, AI Infra Intern (2025.10 – 2026.04): ported FlashAttention, PagedAttention, MoE and GEMM kernels to DCU; debugged KV cache OOMs and RCCL deadlocks
- **Tsinghua CVAiLab**, Core Member (2026.05 – 2026.09): 3D vision and edge inference for a book-organizing humanoid robot; **Gold Medal, World Robot Games**
- **Mimir Client**, Core Developer (2026.08 – present): streaming agent pipeline and tool-calling bridge
- **Beijing Zhiyuan Wujie Tech**, Tech Lead (2025.03 – 2025.09): cloud-edge robot teleoperation platform with TensorRT on Jetson
- **PUMCH (Peking Union Medical College Hospital)**, Researcher (2024.04 – 2025.02): fine-tuned medical VLMs and built a multi-agent RAG pipeline

**Education:** ICT, CAS (M.S., direct admission) · BUPT (B.Eng.) · NTU (visiting research)

**Honors:** World Robot Games Gold · RayNeo AR Agent Competition Gold · IntuitionX Hackathon Best Practice · MCM/ICM Meritorious Winner
