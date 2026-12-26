# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d6336c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--26-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-26, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA joint advisory (Nov 30/Dec 1) with Canadian Cyber Centre; ARTEX in MITRE ATT&CK (S9069); GTIG documents first fully automated exploitation; Wiz reports 4.5× IR surge. ≥12 independent orgs. First trend to reach mainstreaming.
- **local-inference-001** (accelerating, held): 13 new CVEs in 13 days — 2 llama.cpp RPC CRITICAL (CVE-2026-155920 CVSS 9.3, CVE-2026-158483), 4 vLLM, 7 SGLang (incl. pickle RCE). vLLM v0.36.0, SGLang v1.0.1, llama.cpp b13718, Ollama v0.40.26, LocalAI v5.3.1.
- **agentic-injection-001** (accelerating, held): 2 new December arXiv papers — recovery-aware PI survives snapshot restore (24–34% residual), delegation-as-forgery in coding agents (171/286 compromised).
- **llm-frontend-001** (emerging, held): 25+ new Langflow GHSAs (Dec 17). LocalAI v5.3.1 auth/XSS/MCP fixes — now 7th project.
- **ai-supplychain-001** (dormant, held): 39 days silent. Archive at 45 days (Jan 1).
- **Queue**: 22 live (+8 new); study_shelf +2 (Unsloth v0.1.942, ExLlamaV3 v1.7.6).

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-23](https://wiz.io/blog/ai-cyber-incident-trends-data) — Wiz: 4.5× IR surge; CISA joint advisory; MITRE ATT&CK S9069; ≥12 orgs |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-23](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-158483) — llama.cpp RPC OOB via undersized tensor strides; 13 CVEs in 13 days across 3 projects |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-19](https://arxiv.org/abs/2612.31782) — Recovery-aware PI survives snapshot restore (24–34% residual harm); delegation-as-forgery (171/286 compromised) |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-23](https://github.com/mudler/LocalAI/releases) — LocalAI v5.3.1 auth+XSS+MCP fixes; 25+ new Langflow GHSAs Dec 17; 7th independent project |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — 39 days silent; archive at 45 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13718 (2026-12-26); 2 new RPC CVEs (155920 CVSS 9.3, 158483); security floor: ≥b13657
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); v0.40.25 control-token tokenization fix; security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); 4 new CVEs (ReDoS, int overflow, DoS); security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 7 new CVEs incl. pickle RCE (CVE-2026-126021); security floor: ≥1.0.1
- **[LocalAI](https://github.com/mudler/LocalAI)** — v5.3.1 (2026-12-23); auth enforcement fix, SVG XSS fix, MCP tool restriction, CORS hardening
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): sparse-MLA K/V offloading, faster GEMM, ROCm fixes; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.942 (2026-12-24): DeepSeek-V4.1-Flash on 64GB via SSD streaming; Qwen4 48K on 8-10GB GPUs; Gemma 4 E4B on 8GB; DPO/KTO 40% faster; RTX 4070 Ti relevant
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets

## Worth studying

- [Unsloth v0.1.935-942: DeepSeek-V4.1-Flash on 64GB + Qwen4 48K on 8GB GPUs](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-15–24): SSD streaming, 48K context on consumer GPUs, Gemma 4 on 8GB, DPO 40% faster. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.4-1.7.6: sparse-MLA K/V offloading + faster GEMM](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-13–25): system-RAM K/V offloading for sparse-MLA; faster quantization; consumer-GPU relevant.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history.
- [SGLang v1.0.0: hardened admin routes + DeepSeek on 16GB GPU](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-04): DeepSeek-V4-Flash on single 16GB GPU at ~14 tok/s.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.
- [Look Here, Then Decide: Small Decision Models at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B finds 187 memory-safety vulns; runs on RTX 4090.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-26.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
