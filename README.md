# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d6336c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-17-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--17-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-17, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA joint advisory (Dec 1) names ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI — 2nd US government advisory after FBI FLASH. Now ≥11 independent orgs, 2 government agencies, 3+ vendors with production detection rules. First mainstreaming trend in the ledger.
- **local-inference-001** (accelerating, held): +7 new CVEs in 4 days (4 vLLM NVD Dec 14-16 incl. ReDoS affecting v0.35.0, 2 vLLM GHSA Dec 16, 1 SGLang pickle-RCE Dec 14). llama.cpp v1.2.0 (Dec 16): major release with service mode, MoE cache, MCP integration.
- **agentic-injection-001** (accelerating, held): Elastic CVE-2026-142134 (Dec 14, High): AWS HealthOmics MCP server code execution via import hijacking — first MCP CVE from a major cloud provider.
- **llm-frontend-001** (emerging, held): no new evidence (last: Dec 3, 14 days).
- **ai-supplychain-001** (dormant): no revival (last: Nov 17, 30 days).
- **Queue**: 17 live; 2 routed to evidence, 3 dropped (stale >30 days), 5 added.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-01](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA advisory on AOFs; "numerous" incidents across federal/SLTT/CI sectors; 2nd US govt advisory after FBI FLASH |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-16](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-154355) — vLLM ReDoS affecting v0.35.0 (latest); part of 7-CVE batch across vLLM/SGLang Dec 14-16 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-14](https://www.elastic.co/security-labs/threat-command/aws-healthomics-mcp-code-execution-cve-2026-142134) — CVE-2026-142134: AWS MCP server code execution via import hijacking; first MCP CVE from major cloud provider |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 30 days silent |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — v1.2.0 (2026-12-16); service mode, MoE cache, MCP in Llama Chat, ggml v1.3.0; b13409; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.23 (2026-12-14, decision models: Nemotron 3.5, Clef 2); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 24 security PRs; +6 new CVEs Dec 14-16 (ReDoS x2, MRV1 DoS, int overflow, image exhaustion, tokenizer consumption); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); hardened admin routes + 1 new CVE Dec 14 (pickle RCE via RIFE interpolator); 46+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): multi-GPU QSA/DSA sysmem offload fix + hot-token pool; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.935-beta (2026-12-15): DeepSeek-V4.1-Flash-1214 support; RTX 4070 Ti relevant

## Worth studying

- [llama.cpp v1.2.0: service mode, MoE cache, MCP in Llama Chat](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) — ggml-org (2026-12-16): first major versioned release; MCP built-in, service mode, Nemotron 3.5 Decision 8B. Consumer-GPU relevant.
- [Elastic CVE-2026-142134: MCP server code execution via import hijacking](https://www.elastic.co/security-labs/threat-command/aws-healthomics-mcp-code-execution-cve-2026-142134) — Elastic (2026-12-14): crafted WDL.py in workflow bundle runs as MCP server user with AWS creds. Red team takeaway: test MCP server import paths.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history; auth middleware bypass via --root-path fixed.
- [Unsloth v0.1.930-934: 29% VRAM cut + LoRA on RTX 30/40 1.6x faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07-12): GGUF int8 base cuts 29% peak VRAM; RTX 30/40 LoRA 1.57-1.65x faster.
- [ExLlamaV3 v1.7.1-1.7.3: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07-12): sysmem offloading for QSA/DSA cache (Qwen4, DSv4.1).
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-17.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
