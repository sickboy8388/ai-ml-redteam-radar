# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d63384?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--15-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-15, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA multinational advisory "Defending Against Malicious Use of Agentic Offensive Frameworks" (Nov 30, joint with FBI/NCSC-UK/Canadian Cyber Centre) names ARTEX/Cairn/PentAGI/HexStrike/CyberStrikeAI; references BOD 26-04; CISA responding to "numerous" incidents. Microsoft (Nov 6) documents Storm-3358 targeting financial sector. First trend to reach mainstreaming. ≥13 independent orgs, 3+ vendor detection rule sets, government guidance to all sectors.
- **local-inference-001** (accelerating, held): +4 CVEs Dec 14 (3 vLLM: MRV1 DoS HIGH, ReDoS, int overflow with public exploit affecting v0.35.0; 1 SGLang: unsafe pickle deserialization in RIFE interpolator). Advisory velocity sustained: 18 new CVEs in 5 days.
- **agentic-injection-001** (accelerating, held): SRGuard (arXiv Dec 8) — strongest IPI defense for LLM agents (0.8-3.5% ASR vs 5.6-29.8% StepGuard). Sysdig finds 82% of agent credential reads go unlogged.
- **llm-frontend-001** (emerging, held): Open WebUI CVE-2026-140117 (Moderate, CSRF-like). Watching.
- **ai-supplychain-001** (dormant, held): 28 days silent. SGLang pickle deserialization CVE bridges surfaces.
- **Queue**: 22 live (+5 added, 2 routed to evidence). AI-agent defense tooling bar met (Elastic + Wiz + Sophos = 3+ vendors).
- **Daily scheduler**: first daily run since Nov 6 — partial heal of 12-week outage.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-11-30](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks) — CISA multinational advisory on agentic offensive frameworks; ≥13 orgs; 3+ vendor detection; first trend at mainstreaming |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-14](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-151508) — 4 new CVEs Dec 14 (3 vLLM + 1 SGLang pickle deser); 18 CVEs in 5 days |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability; SRGuard defense (Dec 8) achieves 0.8-3.5% ASR → study_shelf |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs; Open WebUI CVE-2026-140117 (Moderate) |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — 28 days silent; SGLang pickle CVE bridges surfaces |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13304 (2026-12-15); Vulkan/CUDA/Hexagon perf; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.23-rc0 (2026-12-14, llama.cpp b13269); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 3 new CVEs Dec 14 (CVE-2026-151508 HIGH MRV1 DoS, CVE-2026-151245 int overflow w/ public exploit); security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); CVE-2026-126021 (Dec 14) unsafe pickle deser in RIFE interpolator; 48+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): QSA/DSA multi-GPU offload fix + hot-token pool; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.934-beta (2026-12-12): 29% VRAM cut via GGUF int8 base, RTX 30/40 LoRA 1.6× faster; RTX 4070 Ti relevant

## Worth studying

- [SRGuard: Step-by-Step Reasoning Guard Against Indirect PI](https://arxiv.org/abs/2612.12436) — arXiv (2026-12-08): LoRA-fine-tuned Qwen3-8B auditor; 0.8-3.5% ASR vs 5.6-29.8% StepGuard. Strongest IPI defense for tool-call agents. Consumer-GPU-sized (8B).
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history; auth middleware bypass via --root-path fixed.
- [Unsloth v0.1.930-934: 29% VRAM cut + LoRA on RTX 30/40 1.6× faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–12): GGUF int8 base cuts 29% peak VRAM; RTX 30/40 LoRA 1.57-1.65× faster.
- [ExLlamaV3 v1.7.1-1.7.3: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–12): sysmem offloading for QSA/DSA cache (Qwen4, DSv4.1).
- [SGLang v1.0.0: hardened admin routes + DeepSeek on 16GB GPU](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-04): DeepSeek-V4-Flash on single 16GB GPU at ~14 tok/s.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.
- [Look Here, Then Decide: Small Decision Models at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B finds 187 memory-safety vulns; 9.8 decisions/sec on RTX 4090.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-15.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
