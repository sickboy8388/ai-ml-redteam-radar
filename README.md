# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d63384?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-18-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--11-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-06, weekly)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA advisory (Dec 1) + NCSC-UK blog (Nov 24) = 3 government agencies with formal ARTEX guidance; W49 forward-looking bet confirmed. Names 6+ agentic offensive frameworks; "numerous AOF-related incidents" across critical infrastructure.
- **local-inference-001** (accelerating, held): 17 new CVEs in 3 days — 9 llama.cpp ZDI batch (Dec 10, incl. UAF RCE CVSS 8.1 no-auth), 4 LMDeploy, 3 SGLang DoS, 1 vLLM. vLLM v0.35.0 ships 24 security PRs incl. auth bypass fix.
- **agentic-injection-001** (accelerating, held): Sysdig: agent logs miss 82% of credential reads, extending Nov 25 findings.
- **llm-frontend-001** (emerging, held): no new advisories since Dec 3.
- **ai-supplychain-001** (accelerating, held): no new evidence.
- **Queue**: 18 live; 2 routed to study_shelf, 5 new items.

## Trends

seed 0 · emerging 1 · accelerating 3 · mainstreaming 1 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-10](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-131837) — llama.cpp server_context_impl UAF RCE (CVSS 8.1, no-auth); part of a 9-CVE ZDI batch; 17 new CVEs across 4 projects in 3 days |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls (permission gating, provenance) reduce to 11% |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-01](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA + CCCS advisory on agentic offensive frameworks; 3rd government agency (after FBI, NCSC-UK) with formal ARTEX guidance |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution; fix 1.13.1 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13171 (2026-12-11); security: 9 new ZDI CVEs Dec 10 (CVE-2026-131828–131837 incl. UAF RCE CVSS 8.1); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22 (2026-12-05, Qwen4-35B-A3B, llama.cpp b13040); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08, 24 security PRs incl. auth bypass fix); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); 3 new DoS CVEs Dec 9-10; 48+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.18.0 (2026-12-04, tool-chain probes, risk taxonomy)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.127.0 (2026-12-02); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.27.0 (2026-12-07)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.2 (2026-12-09): reduced VRAM overhead, GB10/DGX Spark tuning; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.932 (2026-12-10): Qwen4 MoE 2.7x faster, LoRA on GGUF int8 1.65x faster, 29% less peak VRAM; RTX 4070 Ti relevant

## Worth studying

- [Unsloth v0.1.932: Qwen4 MoE 2.7x faster + LoRA on GGUF int8 1.65x faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-10): Qwen4 MoE 2.7x faster; LoRA on GGUF int8 base 1.65x faster, 29% less peak VRAM; Wan 2.2 5B on 8GB GPU; builds on v0.1.929 (Qwen4-35B-A3B, LoRA on GGUF, FP8 on RTX 40-series). RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.2: reduced VRAM overhead, GB10/DGX Spark tuning](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-09): reduced VRAM overhead, GB10/DGX Spark single-chip tuning, DFlash2 for Inkling-2; builds on v1.7.0 (Qwen4, CPU offloading). Consumer-GPU relevant.
- [garak v0.18.0: tool-chain probes and risk taxonomy](https://github.com/NVIDIA/garak/releases/tag/v0.18.0) — NVIDIA garak (2026-12-04): tool-chain interaction probes, risk taxonomy alignment, expanded generative AI security testing. Red team tooling update.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-11.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
