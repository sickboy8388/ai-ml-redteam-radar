# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--05-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-05, daily)

- **llm-frontend-001** (emerging, held): DORMANCY AVERTED — Langflow Dec 3 batch: 25+ new GHSAs (1.0.0–1.13.0) including 3 MCP-specific High vulns (CVE-2026-128867/128876/128877, MCP tool-call/listing code exec + MCP endpoint SSRF). First MCP-specific infrastructure CVEs in a front-end.
- **agentic-offensive-ops-001** (emerging, held): Wiz "In The Wild" (Nov 23) and "Intent IDs" (Nov 25) NOW OPENED with correct URLs — >1,400 exposed ARTEX consoles, real-world campaigns across dozens of orgs, Intent IDs as detection technique. Promoted from observation queue.
- **local-inference-001** (accelerating, held): CVE-2026-137057 llama.cpp integer underflow (8.7), CVE-2026-145037 vLLM protection bypass (7.1), plus 6 more moderate/low CVEs across vLLM and SGLang. llama.cpp b13004, Ollama v0.40.21.
- **agentic-injection-001** (accelerating, held): arXiv Dec 3-4 carries ≥6 papers — OverReach MCP gateway bypass, PrismGuard defense (attack success 36→8%), PvP tool poisoning detection (91.7% TPR), PI systemic vulnerability study (memory poisoning 94%, controls cut to 11%).
- **ai-supplychain-001** (accelerating, held): no new evidence.
- **Queue**: 19 live; 2 promoted to evidence, 4 new items added.

## Trends

seed 0 · emerging 2 · accelerating 3 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-04](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-145037) — vLLM CVE-2026-145037 (7.1): protection mechanism bypass allowing untrusted input; 0.32.0rc0–0.34.0 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04826) — OverReach: permitted MCP tool calls that reach beyond the grant; MCP gateways check name/args but backend resolves related objects → cross-user disclosure |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories/GHSA-mh7g-pmw7-65vw) — IBM Langflow CVE-2026-128867 (High 8.8): MCP tool-call interface code exec via saved-flow instantiation before admin check; 1.0.0–1.13.0 |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | emerging | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz: Intent IDs — ARTEX/Cairn numeric sub-goal counters leak into target artifacts; detection technique via pacing analysis |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13004 (2026-12-05), v1.1.1 (2026-12-04, crash fixes); security: CVE-2026-137057 integer underflow (8.7, Nov 25) + RPC CRITICAL (CVE-2026-137567, 9.3, Nov 26); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.21 (2026-12-04); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); CVE-2026-145037 protection bypass (7.1, Dec 4); security floor: ≥0.31.0 (CVE-2026-114053 code injection)
- **[SGLang](https://github.com/sgl-project/sglang)** — 45+ GHSAs incl. 2 Critical; 2 new low-severity CVEs (Dec 1-4)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening, redirect hop validation)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.26.0 (2026-12-04, Qwen4, Atlas Gated DeltaNet, AMD Radeon AI Pro CI); v5.25.0 Flash Attention default dep
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring, Operations & Findings
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.0 (2026-12-04): improved dense prefill perf, Qwen4 support; v1.6.8 improved CPU offloading; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.929-beta (2026-12-04): Qwen4-35B-A3B from 9.3 GB VRAM, FP8 fine-tuning on RTX 40-series, adamw_4bit_unsloth optimizer; v0.1.926 2x MoE offloading for <16 GB VRAM; RTX 4070 Ti relevant

## Worth studying

- [PrismGuard: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137) — arXiv (2026-12-03): drops attack success from 36.58% to 8.26% on AgentDojo, 138.7ms guard latency (5.2–115x faster than baselines); 89.41% benign utility. Practical defense for tool-using agents.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-05.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
