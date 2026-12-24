# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d63384?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--24-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-24, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA published formal 6-nation alert "Defending Against Malicious Use of Agentic Offensive Frameworks" (Nov 30, updated Dec 15 with SIGMA rules) naming ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI. Cross-referenced by FBI FLASH, UK NCSC, Canadian CCCS. Wiz Dec 17 post: 44 AI/dev platforms breached Oct-Nov. ≥12 independent orgs now document ARTEX. First trend to reach mainstreaming.
- **local-inference-001** (accelerating, held): +13 new CVEs since Dec 12 (2 llama.cpp CRITICAL/HIGH RPC deserialization, 4 vLLM DoS/ReDoS, 7 SGLang incl. unsafe torch.load deserialization). RPC attack surface on llama.cpp now 3 CRITICAL CVEs in 4 weeks. llama.cpp b13683, Ollama v0.40.25, SGLang v1.0.1.
- **agentic-injection-001** (accelerating, held): +1 evidence. Sysdig "coding agent = C2 implant" (Dec 18): agent logs miss 82% of credential reads; 61% auto-approved tool calls. arXiv 2612.23265: PI defenses fail when model is the attacker.
- **llm-frontend-001** (emerging, held): ~311 new Langflow GHSAs (Dec 17) — 10× the Dec 3 batch. Langflow cumulative ~365+ GHSAs in 2026.
- **ai-supplychain-001** (dormant, held): 37 days since last evidence. Archive at 45 days (Jan 1).
- **Queue**: 19 live (+5, -3 dropped, 8 re-dated).

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-17](https://www.wiz.io/blog/defending-against-ai-powered-attacks) — CISA 6-nation alert + SIGMA rules; Wiz: 44 platforms breached; ≥12 orgs |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-23](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-158483) — llama.cpp RPC heap OOB (8.8 HIGH); 3rd CRITICAL RPC CVE in 4 weeks; +13 CVEs since Dec 12 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-18](https://www.sysdig.com/blog/why-your-coding-agent-looks-like-a-c2-implant) — Sysdig: coding agents structurally resemble C2 implants; 82% credential-read miss in agent logs |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-17](https://github.com/advisories?query=langflow+published%3A%3E2026-12-03) — ~311 new Langflow GHSAs (IBM, 1.0.0–1.13.4); cumulative ~365+ in 2026 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — 37 days silent; archive at 45 (Jan 1) |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13683 (2026-12-24); +2 new CVEs Dec 18-23 (CRITICAL RPC OOB + HIGH RPC heap OOB); security floor: ≥b13657
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.25 (2026-12-19); v0.40.26-rc1 (Dec 24, native agent runtime); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); +4 new CVEs Dec 14-16 (DoS/ReDoS); security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); +7 new CVEs Dec 14-23 incl. unsafe deserialization; nvfp4_online quant; 52+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.5 (2026-12-19): sysmem K/V offloading for sparse-MLA models; NemoChonk support; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.941 (2026-12-23): Gemma 4 E4B on 8GB GPUs; Qwen4-35B-A3B 48K on 8-10GB; DeepSeek-V4.1-Flash from 64GB RAM+VRAM; RTX 4070 Ti relevant

## Worth studying

- [Sysdig: Why your coding agent looks like a C2 implant](https://www.sysdig.com/blog/why-your-coding-agent-looks-like-a-c2-implant) — Sysdig (2026-12-18): structural C2 analogy; 82% credential-read miss; 61% auto-approved tool calls. Essential for local agent users.
- [CISA AOF Alert + SIGMA rules](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) — CISA (2026-11-30, updated Dec 15): 6-nation alert with detection rules. Operational defense reference.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history.
- [Unsloth v0.1.935-941: Gemma 4 E4B on 8GB + Qwen4 48K on 8-10GB](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-15–23): consumer-GPU training/inference leaps.
- [ExLlamaV3 v1.7.4-1.7.5: sparse-MLA K/V offloading](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-13–19): VRAM reductions for MLA models.
- [SGLang v1.0.1: nvfp4_online quant + new models](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-22): dense-model FP4 quantization.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats; MITRE ATLAS.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-24.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
