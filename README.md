# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-26-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--23-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-23, daily)

- **local-inference-001** (accelerating, held): 14 new CVEs in 10 days across 3 projects. llama.cpp CVE-2026-155920 CRITICAL 9.3 (3rd RPC OOB in 4 weeks) + CVE-2026-158483 HIGH 8.8. vLLM CVE-2026-151508 HIGH 8.7 (speculative decoding crash). SGLang 7 CVEs incl. CVE-2026-158327 HIGH 8.7 (LoRA DoS). Releases: llama.cpp b13643, Ollama v0.40.25, SGLang v1.0.1, ExLlamaV3 v1.7.5, Unsloth v0.1.940.
- **agentic-offensive-ops-001** (accelerating, held): +3 new primaries: CISA AOF alert (Nov 30, naming 5 AOFs), Microsoft Storm-3358 (Nov 6, Cambodia financial sector), Wiz defense roundup (Dec 17, 44 platforms disclosed intrusions). Government advisory tier now complete: FBI + CISA + NCSC-UK + 6-agency guidance.
- **llm-frontend-001** (emerging, held): 25 new Langflow GHSAs (Dec 17). Now 80+ Langflow GHSAs in 2026. Dormancy averted.
- **agentic-injection-001** (accelerating, held): **DORMANCY WARNING** — 20 days since last evidence (Dec 3). Threshold Dec 24.
- **ai-supplychain-001** (dormant): 36 days silent. Archive at 45 days (Jan 1).
- **Queue**: 26 live (+7 new). First daily since Nov 6 (47-day gap).

## Trends

seed 0 · emerging 1 · accelerating 3 · mainstreaming 0 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-23](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-158483) — llama.cpp RPC heap OOB (HIGH 8.8); 14 new CVEs in 10 days across llama.cpp/vLLM/SGLang |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: memory poisoning 94% ASR; architectural controls reduce to 11%. Dormancy at Dec 24 |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-12-17](https://www.wiz.io/blog/defending-against-ai-powered-attacks) — Wiz: 44 AI platforms disclosed intrusions; CISA AOF alert (Nov 30) names 5 AOFs as active threat |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-17](https://github.com/advisories?query=langflow+published%3A2026-12-17) — 25 new Langflow GHSAs; 80+ total in 2026; CVE-2026-132164 affects through 1.13.1 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 36 days silent, archive at 45 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13643 (2026-12-23); CVE-2026-155920 CRITICAL 9.3 (RPC OOB via zero-stride tensors); slot input validation fix; security floor: >=b13639
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.25 (2026-12-19, NemoChonk/Mistral 5, control-token tokenization fix); security floor: >=0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 4 new NVD CVEs + 2 GHSAs since Dec 13; security floor: >=0.34.0 (CVE-2026-151508 speculative crash fixed 0.34.0)
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); fixes CVE-2026-158327 LoRA DoS + 6 more CVEs; security floor: >=1.0.1
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.5 (2026-12-19): sysmem K/V offloading for sparse-MLA models; faster quantization; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.940 (2026-12-21): NemoChonk-Nano-95B 2x faster on 16GB; Inkling-2-Mini 65% faster on 8GB; Qwen4 48K context on 8-10GB GPUs; RTX 4070 Ti relevant

## Worth studying

- [Unsloth v0.1.935-940: DeepSeek-V4.1-Flash + NemoChonk on 16GB](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-15-21): DeepSeek-V4.1-Flash from 64GB RAM+VRAM; NemoChonk-Nano-95B 2x faster on 16GB; Qwen4 48K on 8-10GB GPUs.
- [CISA AOF Alert: Defending Against Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA (2026-11-30): joint alert naming 5 AOFs as active threat across federal/SLTT/CI.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history.
- [Unsloth v0.1.930-934: 29% VRAM cut + LoRA on RTX 30/40 1.6x faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07-12): GGUF int8 base cuts 29% peak VRAM.
- [ExLlamaV3 v1.7.1-1.7.3: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07-12): sysmem offloading for QSA/DSA cache.
- [SGLang v1.0.0: hardened admin routes + DeepSeek on 16GB GPU](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-04): DeepSeek-V4-Flash on single 16GB GPU at ~14 tok/s.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-23.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
