# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-18-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--04-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-04, daily)

- **agentic-offensive-ops-001** PROMOTED emerging→accelerating: Wiz "In The Wild" (20+ incidents, ARTEX-Harvester, 1,400 exposed consoles), Wiz "Intent IDs" (harness-leaked counters for detection), Sysdig (ARTEX/LLMjacking, FBI FLASH). Now ≥5 orgs with concrete detection artifacts.
- **llm-frontend-001** dormancy AVERTED: 29 new IBM Langflow OSS advisories (Dec 3) including 3 MCP-specific High CVEs (tool-listing RCE, tool-call RCE, MCP SSRF). First MCP-layer CVEs in the app-layer trend.
- **agentic-injection-001** (accelerating, held): OverReach paper — MCP tool calls exceeding grants on 4 backends. 12+ arXiv papers; paper velocity 7th consecutive week ≥10/week.
- **local-inference-001** (accelerating, held): 3 new llama.cpp NVD CVEs + new vLLM/SGLang/LMDeploy CVEs. llama.cpp b12974, Ollama v0.40.21.
- **ai-supplychain-001** (accelerating, held): no new evidence.
- **Study picks**: garak v0.18.0 (intent probes, PDF injection), Unsloth v0.1.927 (Qwen4-35B MoE, FP8 on RTX 40-series).
- **Queue**: 18 live; 2 Wiz posts promoted to evidence (URLs discovered via search).

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-01](https://github.com/advisories/GHSA-p8wj-937f-6rhx) — SGLang CVE-2026-140260: NGRAM speculative decoding behavioral discrepancy; also 3 new llama.cpp NVD CVEs, new vLLM/LMDeploy CVEs |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04826) — OverReach: policy-permitted MCP tool calls return/change data outside the grant on 4 backends; 12+ on-axis arXiv papers this listing |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-23](https://www.wiz.io/blog/agentic-attacks-artex-offensive-ai-frameworks) — Wiz: 20+ incidents in 3 weeks; ARTEX-Harvester across 12+ orgs; 1,400 exposed consoles; FBI FLASH advisory |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories/GHSA-mhqr-6rm2-mjgp) — IBM Langflow 29 new advisories incl. 3 MCP-specific High CVEs: tool-listing RCE, tool-call RCE, MCP SSRF |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12974 (2026-12-04); b12971 RPC allocation cache stale entry fix, b12963 CORS fix; NVD Nov 20-29: CVE-2026-133710 (integer overflow), CVE-2026-134540 (input validation), CVE-2026-137057 (GBNF DoS); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.21 (2026-12-04); sm120 CUDA, llama.cpp b12973; security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); new CVE-2026-139818 (Nov 30, Medium, multimodal uuid spoofing, fixed 0.34.1rc0); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v0.5.23 (2026-11-02); new CVE-2026-140260 (Dec 1, Low, NGRAM behavioral discrepancy); 45+ GHSAs
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.18.0 (2026-12-04): intent/technique probes, hidden-text PDF injection, heatmap reports, reporting taxonomy
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Inkling2 594B/17B-active, LFM3-VL, ExportedModel API, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.9 (2026-12-02): disk caching fixes, batching improvements; v1.6.8 separate draft/target offloading configs
- **[Unsloth](https://unsloth.ai)** — v0.1.929-beta (2026-12-04): Qwen4-35B-A3B MoE (3B active, vision, 1M ctx), FP8 training on RTX 40-series/L4, LoRA on GGUFs, ExLlamaV3+Strata engines; RTX 4070 Ti relevant for FP8 LoRA

## Worth studying

- [garak v0.18.0: Intent/Technique Probes and PDF Injection](https://github.com/NVIDIA/garak/releases/tag/v0.18.0) — NVIDIA garak (2026-12-04): largest release; expands intent and technique probe taxonomy, adds hidden-text PDF injection probe, heatmap report view. Shifts default probes — significant for CI users.
- [Unsloth v0.1.927: Qwen4-35B-A3B MoE + FP8 on RTX 40-series](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) — Unsloth (2026-12-04): Qwen4-35B-A3B (3B active, vision, 1M context) on consumer GPUs; FP8 training on RTX 40-series; LoRA on GGUFs; ExLlamaV3 integration. RTX 4070 Ti relevant for FP8 LoRA.
- [Unsloth v0.1.924: Inkling 2 Mini fine-tuning at 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Unsloth (2026-11-24): LoRA/QLoRA on Kaggle 2×T4; 17.5 GB q4_k_m GGUF export; FlexAttention 15% faster on Ampere+. Directly relevant for RTX 4070 Ti fine-tuning.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, secrets in prompts, model key theft, LLMjacking; System 1 PI classifiers; MITRE ATLAS mappings. First major security product operationalizing AI-agent defense.
- [Look Here, Then Decide: Small Decision Models Find Memory-Safety Vulns at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B on GB10/RTX 4090 searched 4,000+ projects, confirmed 187 findings (12 critical); 9.8 decisions/sec on consumer GPU.
- [SideTaskBench: Measuring Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time; rises to 57% when mechanisms overlap. Test for agent authorization boundaries.
- [Analysis of Local Open-Weight LLM Agents on Vulnerability-Reproduction Tasks](https://arxiv.org/abs/2611.06257) — arXiv (2026-11-04): 12 local configs (4B–27B) on CyberGym vuln-reproduction tasks; quantization doesn't change solvability, MoE faster. Directly relevant for red-teaming with consumer GPUs.
- [KVGuard: A KV Cache Safety Checker for LLM Serving Systems](https://arxiv.org/abs/2611.06138) — arXiv (2026-11-04): finds KV-cache memory-safety bugs in vLLM/SGLang; 8 previously unknown violations at 3–7.4% overhead.
- [Sysdig: three layers of open source defense for AI coding agents](https://www.sysdig.com/blog/three-layers-of-open-source-defense-for-ai-coding-agents-openshell-prempti-and-falco) — Sysdig (2026-10-27): OpenShell + Prempti + Falco layered defense blueprint for securing AI coding agents.
- [Sysdig: why every ML pickle defense is bypassed](https://www.sysdig.com/blog/in-a-pickle-why-every-pickle-defense-in-machine-learning-is-bypassed-the-same-way) — Sysdig Threat Research (2026-10-27): weights_only, safe_mode and scanners all fall to checker/loader differentials.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-04.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
