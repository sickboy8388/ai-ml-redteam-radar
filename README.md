# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-21-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--08-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-08, daily)

- **local-inference-001** (accelerating, held): llama.cpp b13050–b13069 (Dec 7-8) patches 3 memory safety bugs — int32 overflow in vocab detokenize (OOB r/w), CUDA cumsum row-stride (writes outside view), SYCL get_rows integer overflow. SGLang v1.0.0 (Dec 4) ships major security hardening: admin routes require separate `--admin-api-key`, credentials removed from logs, cross-request spec-decode data leak fixed. No new CVEs since Dec 4.
- **1b engineering stack**: Unsloth v0.1.930 (Dec 7) — GGUF int8 base makes LoRA 1.65× faster on RTX 30/40, 29% VRAM cut via system RAM offload; ExLlamaV3 v1.7.1 (Dec 7) — much reduced VRAM overhead for larger chunks.
- **transformers v5.25.0** (Dec 1): Hub kernels now auto-load by default (`use_kernels=True`) — potential supply-chain exposure queued for analysis.
- Other trends unchanged: no new CVEs, advisories, papers, or vendor blog posts since the Dec 6 weekly.

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-08](https://github.com/ggml-org/llama.cpp/releases) — llama.cpp b13059 int32 overflow in vocab detokenize → OOB read/write; SGLang v1.0.0 ships admin-api-key separation and cross-request data leak fix |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls (permission gating, provenance) reduce to 11% |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: harness-leaked counters in victim logs enable cross-campaign linking; FBI FLASH confirms ARTEX as active threat |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution; fix 1.13.1 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13069 (2026-12-08); b13059 patches int32 overflow OOB r/w in vocab detokenize; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22-rc0 (2026-12-05, pre-release, no security fixes); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); 4 CVEs Nov 30-Dec 4 (incl. CVE-2026-145037 protection bypass); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04): major security hardening (admin-api-key separation, credential scrubbing, cross-request data leak fix, regex DoS prevention)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.27.0 (2026-12-07); v5.25.0 makes Hub kernels default (supply-chain note)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.1 (2026-12-07): reduced VRAM overhead for larger chunks; GB10/DGX Spark tuning
- **[Unsloth](https://unsloth.ai)** — v0.1.930-beta (2026-12-07): GGUF int8 base LoRA 1.65× faster, 29% VRAM cut, INT8 full fine-tuning 1.3× faster; RTX 4070 Ti relevant

## Worth studying

- [SGLang v1.0.0: major security hardening release](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) — SGLang (2026-12-04): admin routes require separate `--admin-api-key`; credentials scrubbed from logs; cross-request spec-decode leak fixed; regex DoS prevention; FIPS opt-in. Essential security upgrade.
- [Unsloth v0.1.930: GGUF int8 base LoRA 1.65× faster + 29% VRAM cut](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07): GGUF int8 base on RTX 30/40; GGUF weights to system RAM saves 29% peak VRAM; INT8 full fine-tuning 1.3× faster; Qwen4 2× faster on <24 GB. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.1: reduced VRAM overhead for larger chunks](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07): much reduced VRAM overhead; GB10/DGX Spark tuning. Consumer-GPU relevant.
- [FBI FLASH on ARTEX: AI agent offensive framework as active threat](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; Chinese models dominant; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, LLMjacking; System 1 PI classifiers; MITRE ATLAS mappings.
- [Unsloth v0.1.924: Inkling 2 Mini fine-tuning at 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Unsloth (2026-11-24): LoRA/QLoRA on 2×T4; 17.5 GB q4_k_m GGUF export; FlexAttention 15% faster on Ampere+.
- [Look Here, Then Decide: Small Decision Models at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B finds 187 memory-safety vulns; 9.8 decisions/sec on RTX 4090.
- [SideTaskBench: Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time.
- [Analysis of Local LLM Agents on Vulnerability-Reproduction Tasks](https://arxiv.org/abs/2611.06257) — arXiv (2026-11-04): 12 local configs on CyberGym; quantization doesn't change solvability.
- [KVGuard: KV Cache Safety Checker for LLM Serving Systems](https://arxiv.org/abs/2611.06138) — arXiv (2026-11-04): finds KV-cache bugs in vLLM/SGLang; 8 previously unknown violations.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-08.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
