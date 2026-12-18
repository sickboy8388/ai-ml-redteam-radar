# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d9480f?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-22-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--18-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-18, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA published "Defending Against Malicious Use of Agentic Offensive Frameworks" (Nov 30) — government advisories now span 3 countries (US FBI + CISA, Canada, UK-NCSC); ≥10 independent orgs document ARTEX; production detection rules from 3+ vendors. First trend to reach mainstreaming.
- **local-inference-001** (accelerating, held): 5 new CVEs (4 vLLM Dec 14-16 + 1 SGLang pickle RCE Dec 14, all Medium). llama.cpp b13435, Ollama v0.40.24, Unsloth v0.1.936.
- **agentic-injection-001** (accelerating, held): Paper velocity EXTREME — ≥25 arXiv papers Dec 15-17. Key: "Delegation Is the Attack Surface" (60% IPI ASR across 36 real repos in coding agents).
- **llm-frontend-001** (emerging, held): 25 new Langflow GHSAs Dec 17 (1.0.0-1.13.4). Third batch in 7 weeks; 80+ total 2026 Langflow GHSAs.
- **ai-supplychain-001** (dormant, held): 31 days since last evidence. No revival signal.
- **Queue**: 22 live (+7, -2 routed to evidence); 2 re-dated.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-17](https://www.wiz.io/blog/defending-against-ai-powered-attacks) — CISA advisory (Nov 30) + Wiz confirms 44 AI platforms compromised Oct-Nov; government advisories from 3 countries |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-16](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-154355) — 4 new vLLM CVEs + 1 SGLang pickle RCE; advisory velocity sustained |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-16](https://arxiv.org/abs/2612.26127) — IPI as forgery in coding agents: 60% delegation ASR across 36 real repos; payout changes and secret exfil in 16-24/24 runs |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-17](https://github.com/advisories?query=langflow+published%3A%3E2026-12-12) — 25 new Langflow GHSAs: 3rd batch in 7 weeks, 80+ total 2026 |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — 31 days silent; archive at 45 (Jan 1) |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13435 (2026-12-17); no new security fixes since ZDI batch Dec 10; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.24 (2026-12-17, Qwen4 crash fix); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 24 security PRs + 4 new CVEs Dec 14-16 (ReDoS, int overflow, draft-token DoS); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); +CVE-2026-126021 pickle RCE (Dec 14); 46+ GHSAs total; DeepSeek on 16GB GPU
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): multi-GPU hot-token pool fix; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.936-beta (2026-12-17): Qwen4-35B-A3B at 48K context on 8-10GB GPUs; RTX 5070 30% faster at 32K; LoRA+/PiSSA/GRPO training; RTX 4070 Ti relevant

## Worth studying

- [CISA: Defending Against Malicious Use of Agentic Offensive Frameworks](https://content.govdelivery.com/accounts/USDHSCISA/bulletins/434989d) — CISA (2026-11-30): US government defensive alert naming all 5 major agentic offensive frameworks; "numerous incidents" across federal/SLTT/critical-infrastructure.
- [Delegation Is the Attack Surface: IPI as Forgery in Coding Agents](https://arxiv.org/abs/2612.26127) — arXiv (2026-12-16): delegation-without-specification makes coding agents treat attacker-planted requests as user instructions; 60% ASR across 36 real repos.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history; auth middleware bypass via --root-path fixed.
- [Unsloth v0.1.930-936: 29% VRAM cut + Qwen4 48K on 8GB GPUs](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–17): GGUF int8 base cuts 29% peak VRAM; Qwen4-35B-A3B at 48K context on consumer GPUs.
- [ExLlamaV3 v1.7.1-1.7.4: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–13): sysmem offloading for QSA/DSA cache (Qwen4, DSv4.1).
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-18.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
