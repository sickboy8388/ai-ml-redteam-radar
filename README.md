# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d6336c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--19-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-19, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA advisory (Dec 1) names ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI; "numerous" federal/SLTT/CI incidents. 2nd US government advisory after FBI FLASH. Mainstreaming bar met: 2 government agencies + 4+ vendors with production detection + ≥10 orgs. First mainstreaming in ledger history.
- **local-inference-001** (accelerating, held): NEW CVE-2026-155920 (CRITICAL 9.3, Dec 18) — llama.cpp ggml-rpc OOB read/write via zero-stride tensors; 3rd critical RPC vuln. 6 new vLLM GHSAs (2 High). Ollama v0.40.23-24.
- **llm-frontend-001** (emerging, held): 25 new Langflow GHSAs (Dec 17, IBM batch, 1.0.0–1.13.4); 3rd consecutive batch. Langflow alone: 80+ GHSAs in 2026.
- **agentic-injection-001** (accelerating, held): No new evidence (last: Dec 3, 16 days). Evidence count fixed 11→10.
- **ai-supplychain-001** (dormant): No reactivation signal (last: Nov 17, 32 days).
- **Queue**: 22 live (+6 new).

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-18](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-155920) — llama.cpp ggml-rpc CRITICAL 9.3 OOB read/write via zero-stride tensors; 3rd critical RPC vuln |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls reduce to 11% |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | mainstreaming | [2026-12-01](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA advisory on AOFs; "numerous" federal incidents; 2nd US government advisory after FBI FLASH |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-17](https://github.com/advisories?query=langflow+published%3A%3E2026-12-01) — 25 new Langflow GHSAs (IBM, Dec 17); 3rd consecutive batch; 80+ total in 2026 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 32 days silent |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13494 (2026-12-19); CVE-2026-155920 CRITICAL 9.3 (Dec 18, ggml-rpc OOB r/w); security floor: ≥b13468 (post-fix)
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.24 (2026-12-17, MolmoWeb2 browser agent); v0.40.23 (Dec 14, GGUF truncation error reporting); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 6 new GHSAs Dec 14-16 (2 High: MRV1 DoS, image mem exhaustion); security floor: ≥0.35.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); 1 new GHSA Dec 14 (unsafe torch.load); 45+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): multi-GPU QSA/DSA offload fixes, hot-token pool; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.937-beta (2026-12-18): DeepSeek-V4.1-Flash SSD offloading, Qwen4-35B-A3B 48K on 8-10GB GPUs, 30% faster Qwen4; RTX 4070 Ti relevant

## Worth studying

- [CVE-2026-155920: llama.cpp RPC server CRITICAL OOB read/write](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-155920) — NVD (2026-12-18): zero-stride Q8_0 tensor bypasses bounds → unauthenticated remote memory r/w; 3rd critical ggml-rpc vuln.
- [Sysdig: Why your coding agent looks like a C2 implant](https://www.sysdig.com/blog/why-your-coding-agent-looks-like-a-c2-implant) — Sysdig (2026-12-18): agent harness as C2 analogy; agent logs miss 82% of credential reads; kernel-level detection as the layer that can't be PI'd.
- [Unsloth v0.1.935-937: DeepSeek-V4.1-Flash + Qwen4 48K on 8-10GB GPUs](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-15–18): DeepSeek-V4.1-Flash SSD offloading; Qwen4 48K on 8-10GB GPUs; consumer-GPU inference accelerating.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history.
- [SGLang v1.0.0: hardened admin routes + DeepSeek on 16GB GPU](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-04): DeepSeek-V4-Flash on single 16GB GPU at ~14 tok/s.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.
- [Look Here, Then Decide: Small Decision Models at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B finds 187 memory-safety vulns; 9.8 decisions/sec on RTX 4090.
- [SideTaskBench: Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-19.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
