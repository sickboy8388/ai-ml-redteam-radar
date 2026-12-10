# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--10-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-10, daily)

- **agentic-offensive-ops-001** (accelerating, held): AWS MadPot 12-month review (Dec 3) — 94-action AI agent intrusion in 12.7 min against MCP server decoy; AI exploits rose 800% Q1→Q3. Now ≥8 independent orgs. Wiz Red Agent telemetry (Dec 8): 36% find first critical within 1 hour.
- **local-inference-001** (accelerating, held): 6 new CVEs — 4 LMDeploy (Dec 8, video/image/URL DoS + file disclosure), 2 SGLang (Dec 9, unauthenticated DoS CVSS4 8.7). vLLM v0.35.0 (Dec 8, 1709 commits). llama.cpp b13132 (Dec 9, hardening).
- **agentic-injection-001** (accelerating, held): Sysdig (Dec 8) — agent logs miss 82% of credential reads; kernel 7:1 process ratio. 16+ new arXiv papers Dec 7-9 incl. BadCarrier GraphRAG PI (AAAI-27), charset smuggling (USENIX Security 2027).
- **ai-supplychain-001** (accelerating, held): no new compromise; velocity sustained.
- **llm-frontend-001** (emerging, held): no new advisories since Dec 3.
- **Queue**: 22 live (+4 added, 2 resolved to study_shelf).

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-09](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-149106) — SGLang CVE-2026-149106 (CVSS4 8.7): unauthenticated DoS via OOB token IDs; part of 6-CVE batch across SGLang/LMDeploy |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-09](https://arxiv.org/abs/2612.14246) — BadCarrier: GraphRAG prompt injection bypassing retrieval relevance, 52-93% ASR (AAAI-27); 16+ new papers Dec 7-9 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-12-03](https://aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence) — AWS MadPot: 94-action AI agent intrusion in 12.7 min; AI exploits rose 800% Q1→Q3; 8th independent org |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP code execution; fix 1.13.1 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13132 (2026-12-09, hardening: overrun fix, bounds checks); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22-rc1 (2026-12-05); v0.40.21 latest stable (2026-12-04, Qwen4-35B-A3B, llama.cpp b12973); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08, 1709 commits, Python 3.14 default, CUDA 13.2.1; Mamba1 removed); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — 4 new CVEs Dec 1-9 (CVE-2026-140260/144771/149106/149140); 47+ GHSAs total
- **[LMDeploy](https://github.com/InternLM/lmdeploy)** — 4 new CVEs Dec 8 (CVE-2026-147268/147269/147270/147271: video/image/URL DoS + file disclosure; 0.12.3–0.18.0)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.2 (2026-12-09): DFlash2 for Inkling-2, reduced VRAM overhead, faster autotune; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.931-beta (2026-12-08): Qwen4 MTP 3-token drafting, LoRA→GGUF, Muon 8-bit optimizer, FP8 on RTX 40-series; RTX 4070 Ti relevant

## Worth studying

- [Sysdig: What AI agents don't log](https://www.sysdig.com/blog/what-ai-agents-dont-log) — Sysdig (2026-12-08): kernel sensor vs agent logs — 82% credential reads invisible; 7:1 process ratio; 20% sessions unlogged. Essential for agent auditing.
- [BadCarrier: Exploiting GraphRAG for Prompt Injection](https://arxiv.org/abs/2612.14246) — arXiv (2026-12-09, AAAI-27): black-box document injection bypasses GraphRAG retrieval; 52-93% ASR. Relevant for RAG pipelines.
- [Unsloth v0.1.931: Qwen4 MTP 3-token drafting + Muon 8-bit](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-08): 3-token MTP on NVIDIA/AMD; LoRA→GGUF; Muon 15.5% memory savings; FP8 on RTX 40. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.2: DFlash2, reduced VRAM](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-09): DFlash2 for Inkling-2, reduced VRAM at larger chunks, faster autotune. Consumer-GPU relevant.
- [FBI FLASH on ARTEX: AI agent offensive framework as active threat](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; Chinese models dominant; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, LLMjacking; MITRE ATLAS mappings.
- [Unsloth v0.1.924: Inkling 2 Mini fine-tuning at 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Unsloth (2026-11-24): LoRA/QLoRA on 2×T4; 17.5 GB GGUF export; FlexAttention 15% faster.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-10.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
