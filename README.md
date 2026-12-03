# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-20-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--03-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-03, daily)

- **agentic-offensive-ops-001** PROMOTED emerging→accelerating: Wiz "In The Wild" (Nov 23) documents 20+ additional incidents, 1400+ exposed ARTEX consoles, leaked operator logs; Wiz "Intent IDs" (Nov 25) provides forensic linking guidance; Sysdig traces VAPT predecessor (Jun 2026) and cites FBI FLASH (Nov 13); CSA documents Amazon-observed self-funding credential loop. Now ≥6 independent orgs.
- **llm-frontend-001** (emerging, held): dormancy averted — 25 new Langflow GHSAs (Dec 3) including 3 MCP-specific High flaws: MCP tool-listing code execution (8.8), MCP tool-call RCE (8.8), MCP endpoint SSRF leaking auth headers (8.5). First CVEs specifically in MCP endpoints of a shipping product.
- **agentic-injection-001** (accelerating, held): arXiv Dec 1-3 carries ≥5 papers — Multi Surface Attack (up to 100% ASR via weakest surface), SemFW intent-bound MCP authorization (≤4.2% attack success), LotAGuard eBPF monitor (0% FP on SWE-bench). Paper velocity sustained ≥5/week for 6th consecutive week.
- **local-inference-001** (accelerating, held): 2 new Moderate llama.cpp GHSAs (Nov 29), 1 new vLLM CVE (Nov 30). LocalAI v5.0.0-v5.1.1 with security-relevant P2P and registration token changes. llama.cpp b12939 (Dec 3).
- **ai-supplychain-001** (accelerating, held): transformers v5.25.0 (Dec 1) makes Hub kernels default → supply-chain surface expansion queued.
- **Queue**: 20 live; 3 promoted to evidence (Wiz x2, CSA), 5 new items added.

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-11-26](https://nvd.nist.gov/vuln/detail/CVE-2026-137567) — llama.cpp RPC server OOB write (CVSS4 9.3 CRITICAL): unauthenticated heap write via zero-element tensors; b11450–b12658 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-02](https://arxiv.org/abs/2612.04309) — Multi Surface Attack: routing through weakest agent surface raises ASR up to 100%; 9 surfaces × 5 LLMs benchmark |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: forensic linking of ARTEX/Cairn campaigns via leaked task counters across AWS/Azure |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories/GHSA-mhqr-6rm2-mjgp) — Langflow MCP tool-listing code execution (High 8.8): first CVEs specifically in MCP endpoints of a shipping product |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12939 (2026-12-03); security: ZDI RCE trio (CVE-2026-126974/126975/126976, Nov 18) + RPC CRITICAL (CVE-2026-137567, Nov 26) + 2 Moderate GHSAs (Nov 29); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.20-rc1 (2026-11-28); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16, extensible KV cache default); CVE-2026-139818 (Nov 30, multimodal UUID authenticity); security floor: ≥0.31.0 (CVE-2026-114053 code injection)
- **[SGLang](https://github.com/sgl-project/sglang)** — v0.5.23 (2026-11-02); 45+ GHSAs incl. 2 Critical; CVE-2026-140260 (Dec 1, Low, NGRAMWorker)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v5.1.1 (2026-11-30); security: P2P per-machine revocable invites, registration token isolation, K8s write-restricted by default
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.25.1 (2026-12-02); note: v5.25.0 makes Hub kernels default (`use_kernels=True`), expanding supply-chain surface
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring, Operations & Findings
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.9 (2026-12-02): improved batching, Inkling2 disk caching; v1.6.8 CPU offloading improvements; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.926-beta (2026-11-30): 2x better MoE perf on GPUs <16GB, online DPO/GKD 7.7x faster; RTX 4070 Ti relevant

## Worth studying

- [Living-off-the-Agent: LotAGuard eBPF/Sysmon Agent Security Monitor](https://arxiv.org/abs/2612.03557) — arXiv (2026-12-02): links MCP tool calls to OS process trees; detects all 16 Class-I attacks at 0% FP on 100 SWE-bench Verified tasks. Practical for anyone running coding agents on Linux.
- [Unsloth v0.1.926: MoE Offloading for <16GB GPUs](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) — Unsloth (2026-11-30): 2x MoE perf on GPUs under 16 GB; online DPO/GKD 7.7x faster; GRPO decoding 7x faster. Directly relevant for RTX 4070 Ti fine-tuning.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, secrets in prompts, model key theft, LLMjacking; System 1 PI classifiers; MITRE ATLAS mappings. First major security product operationalizing AI-agent defense.
- [Look Here, Then Decide: Small Decision Models Find Memory-Safety Vulns at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B on GB10/RTX 4090 searched 4,000+ projects, confirmed 187 findings (12 critical); 9.8 decisions/sec on consumer GPU.
- [SideTaskBench: Measuring Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time; rises to 57% when mechanisms overlap. Test for agent authorization boundaries.
- [Analysis of Local Open-Weight LLM Agents on Vulnerability-Reproduction Tasks](https://arxiv.org/abs/2611.06257) — arXiv (2026-11-04): 12 local configs (4B–27B) on CyberGym vuln-reproduction tasks; quantization doesn't change solvability, MoE faster. Directly relevant for red-teaming with consumer GPUs.
- [KVGuard: A KV Cache Safety Checker for LLM Serving Systems](https://arxiv.org/abs/2611.06138) — arXiv (2026-11-04): finds KV-cache memory-safety bugs in vLLM/SGLang; 8 previously unknown violations at 3–7.4% overhead.
- [Sysdig: three layers of open source defense for AI coding agents](https://www.sysdig.com/blog/three-layers-of-open-source-defense-for-ai-coding-agents-openshell-prempti-and-falco) — Sysdig (2026-10-27): OpenShell + Prempti + Falco layered defense blueprint for securing AI coding agents.
- [Sysdig: why every ML pickle defense is bypassed](https://www.sysdig.com/blog/in-a-pickle-why-every-pickle-defense-in-machine-learning-is-bypassed-the-same-way) — Sysdig Threat Research (2026-10-27): weights_only, safe_mode and scanners all fall to checker/loader differentials.

## How it works

A scheduled routine runs a fixed prompt: *read `AGENTS.md`, then `routines/daily.md`, and
execute it.* The agent sweeps the sources in [`SOURCES.md`](SOURCES.md), routes new
published artifacts into the [trend ledger](TRENDS.md), writes a dated report under
[`reports/`](reports/), regenerates this page, and commits. A weekly routine recalibrates
trends and prunes.

This is a **radar**: it points to published research, tools, and advisories and summarizes
their significance. It tracks artifacts — it is not a runbook and stores no operational
payloads or jailbreak strings.

---
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-03.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
