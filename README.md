# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d63384?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-20-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--25-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-25, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA alert (Dec 1) + Canadian CCCS names all 5 agentic offensive frameworks as active threats across FCEB/SLTT/critical infrastructure. ≥11 independent orgs, 2 government advisories, 3+ vendor detection rule sets. First mainstreaming trend in ledger history.
- **local-inference-001** (accelerating, held): 13 new CVEs in 12 days — 2 llama.cpp CVSS 9.3 CRITICAL (RPC OOB), 4 vLLM (incl. unpatched int8 MoE overflow), 7 SGLang (incl. pickle RCE). Advisory velocity: ~1 CVE/day sustained 5th consecutive month.
- **agentic-injection-001** (accelerating, held): dormancy AVERTED. Sysdig "coding agent = C2 implant" (Dec 18) — agent logs miss 82% of credential reads; kernel monitoring only reliable layer.
- **llm-frontend-001** (emerging, held): dormancy AVERTED. 311 new Langflow GHSAs (Dec 17); 340+ total in 2026.
- **ai-supplychain-001** (dormant, held): no revival signal. Archive at 45 days (Jan 1) if silent.
- **Queue**: 20 live; 2 routed to evidence (CISA + Langflow), 2 routed to study_shelf, 8 new items.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-01](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA alert naming ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI; ≥11 orgs; Wiz 4.5× IR surge |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-23](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-158483) — llama.cpp RPC OOB via undersized tensor strides; 13 new CVEs in 12 days across 3 projects |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-18](https://www.sysdig.com/blog/why-your-coding-agent-looks-like-a-c2-implant) — Sysdig: coding agents as C2; 82% credential reads invisible to agent logs; kernel monitoring recommended |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-17](https://github.com/advisories?query=langflow+published%3A%3E2026-12-13) — 311 new Langflow GHSAs; 340+ total in 2026 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — 38 days silent; archive at 45 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13710 (2026-12-25); 2 new RPC CVEs (CVSS 9.3 CRITICAL); security floor: ≥b13657
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); no security fixes since v0.40.22; security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 4 new CVEs Dec 14-16 (incl. unpatched int8 MoE integer overflow); security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 7 new CVEs Dec 14-23 (incl. pickle RCE CVE-2026-126021); security floor: ≥1.0.1
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.18.0 (2026-12-04); AgentBreaker probe for agentic loop testing
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): faster GEMM kernels, Inkling-2 TP, sysmem offloading for sparse-MLA; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.942-beta (2026-12-24): DeepSeek-V4.1-Flash, Git in Chat, Connect Apps, Qwen4 GGUF training; RTX 4070 Ti relevant

## Worth studying

- [CISA Alert: Defending Against Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA (2026-12-01): government advisory naming all 5 frameworks; essential ARTEX mainstreaming context.
- [Sysdig: Why your coding agent looks like a C2 implant](https://www.sysdig.com/blog/why-your-coding-agent-looks-like-a-c2-implant) — Sysdig (2026-12-18): agent-log visibility gap quantified; must-read for coding agent deployments.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history; auth middleware bypass via --root-path fixed.
- [Unsloth v0.1.930-934: 29% VRAM cut + LoRA on RTX 30/40 1.6× faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–12): GGUF int8 base cuts 29% peak VRAM; RTX 30/40 LoRA 1.57-1.65× faster.
- [ExLlamaV3 v1.7.1-1.7.6: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–25): sysmem offloading for QSA/DSA cache (Qwen4, DSv4.1); faster GEMM kernels.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-25.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
