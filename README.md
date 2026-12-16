# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-2f9e44?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--16-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-16, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA alert "Defending Against Malicious Use of AOFs" (Dec 1, joint with Canadian CC) opened this session — names ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI; "numerous incidents" across FCEB/SLTT/CI. Stated mainstreaming gate (CISA/NCSC guidance) now met. First trend to reach mainstreaming in ledger history. ≥12 independent orgs.
- **local-inference-001** (accelerating, held): 13 new CVEs caught (missed by W50 weekly or published after): 5 LM Studio (ZDI batch, inc. CVE-2026-133995 MCP RCE CVSS 9.8 CRITICAL — first MCP-specific CVE in a local inference server), 4 LMDeploy (resource exhaustion + file disclosure), 3 vLLM (inc. HIGH DoS), 1 SGLang pickle deserialization. Now ≥9 projects with CVEs.
- **agentic-injection-001** (accelerating, held): No new evidence (last: Dec 3, 13 days). LM Studio MCP RCE cross-referenced.
- **llm-frontend-001** (emerging, held): No new advisories (last: Dec 3, 13 days). Open WebUI CSRF (Moderate, Dec 10) queued.
- **ai-supplychain-001** (dormant, held): SGLang pickle CVE noted but insufficient for reactivation (single project, 29 days since last evidence).
- **Queue**: 22 live (+5 new, +2 routed to evidence); first daily run in 40 days.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-14](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-151508) — vLLM speculative-token DoS (HIGH 8.7); 13 new CVEs across 4 projects since weekly |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls reduce to 11% |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-01](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA AOF alert; ≥12 orgs; FBI + CISA + Canadian CC government advisories |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 29 days silent |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13361 (2026-12-16); b13350 fixes RPC server stale-graph crash; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.23-rc2 (2026-12-14, pre-release; no security changes); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 3 new CVEs Dec 14 (1 HIGH DoS); security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); new pickle-deserialization CVE Dec 14; security floor: check RIFE interpolator
- **[LM Studio](https://lmstudio.ai)** — 5 new ZDI CVEs Dec 9 inc. CRITICAL MCP RCE (CVE-2026-133995 CVSS 9.8); first MCP-specific CVE in a local inference server
- **[LMDeploy](https://github.com/InternLM/lmdeploy)** — 4 new CVEs Dec 8 (resource exhaustion, file disclosure); through 0.18.0
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): QSA/DSA multi-GPU offload fix + hot-token pool; consumer-GPU relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.935-beta (2026-12-15): DeepSeek-V4.1-Flash local, INT8 LoRA on RDNA4, 2 GiB VRAM reserve on 16GB cards; RTX 4070 Ti relevant

## Worth studying

- [CISA: Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA (2026-12-01): first US government alert on AOFs. Essential defensive context.
- [LM Studio 5-CVE ZDI Batch incl. MCP RCE](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-133995) — ZDI (2026-12-09): CVSS 9.8 CRITICAL unauth RCE via MCP tool schema; first MCP-specific CVE in a local inference server.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history; auth middleware bypass via --root-path fixed.
- [Unsloth v0.1.930-935: 29% VRAM cut + DeepSeek-V4.1-Flash local](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–15): GGUF int8 base cuts 29% peak VRAM; DeepSeek-V4.1-Flash on 64GB; INT8 LoRA on RDNA4.
- [ExLlamaV3 v1.7.1-1.7.4: sysmem offloading + multi-GPU hot-token pool](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–13): sysmem offloading for QSA/DSA cache (Qwen4, DSv4.1).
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-16.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
