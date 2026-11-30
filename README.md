# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--11--30-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-11-30, daily)

- **agentic-offensive-ops-001** PROMOTED emerging→accelerating: resolved Wiz slug-mismatch blocker — "Agentic Attacks: In The Wild" (Nov 23) documents 20+ new incidents, ARTEX-Harvester across 12+ orgs, 1,400 exposed consoles; "Intent IDs" (Nov 25) details ARTEX/Cairn log-artifact detection technique; Sysdig TRT (Nov 20) corroborates with FBI FLASH, 1,600 consoles, $740K unauthorized spend, self-sustaining LLMjacking loop. Now ≥5 independent orgs.
- **llm-frontend-001** DEMOTED emerging→dormant: 22 days since last evidence (Nov 8 Langflow CVE); no new Open WebUI, Langflow, or LiteLLM advisories today.
- **local-inference-001** (accelerating, held): 2 new Moderate llama.cpp CVEs on Nov 29 (CVE-2026-138092 ggml_roll, CVE-2026-138094 ggml_acc_impl); llama.cpp b12856 (Nov 30).
- **agentic-injection-001** (accelerating, held): arXiv Nov 26 listing carries ≥6 agent-security papers including defense-poisoning (2611.33385) and recovery-phase risks (2611.33605).
- **ai-supplychain-001** (accelerating, held): Elastic 3rd-org corroboration of agent-framework compromise with 6-min detection and IoCs (Nov 18).
- **Queue**: 19 live; 2 promoted to evidence (Wiz In The Wild + Intent IDs), 4 new items added.

## Trends

seed 0 · emerging 0 · accelerating 4 · mainstreaming 0 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-11-26](https://nvd.nist.gov/vuln/detail/CVE-2026-137567) — llama.cpp RPC server OOB write (CVSS4 9.3 CRITICAL): unauthenticated heap write via zero-element tensors; b11450–b12658 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-11-22](https://arxiv.org/abs/2611.29217) — PJBack: persistent jailbreak backdoor with 93.9% ASR across 8 LLMs (7B–70B), bypasses all 7 evaluated defenses |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: ARTEX/Cairn counters leak into AWS/Azure telemetry; FBI FLASH confirms multi-sector use; 1,600 exposed consoles |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | dormant | [2026-11-08](https://github.com/advisories/GHSA-54m9-hhxp-c88f) — IBM Langflow CVE-2026-97677 (High 8.1): path traversal → arbitrary file read/write |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12856 (2026-11-30); security: ZDI RCE trio (CVE-2026-126974/126975/126976, Nov 18) + RPC CRITICAL (CVE-2026-137567, Nov 26) + 2 Moderate (CVE-2026-138092/138094, Nov 29); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.19 (2026-11-26), v0.40.20-rc0 (Nov 28); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16, extensible KV cache default); 7 new CVEs Nov 2026; security floor: ≥0.31.0 (CVE-2026-114053 code injection)
- **[SGLang](https://github.com/sgl-project/sglang)** — 45+ GHSAs incl. 2 Critical; CVE-2026-127222 missing-auth LoRA endpoint (Nov 18)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening, redirect hop validation)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Inkling2 594B/17B-active, LFM3-VL, ExportedModel API, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring, Operations & Findings
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.7 (2026-11-13): multi-device quantization fix, pipelined prefill; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.925-beta (2026-11-25): Inkling 2 Mini fine-tuning 1.8–3.1× faster at 50% less VRAM; decode 1.9× faster on 8–12 GB GPUs; fp8 diffusion base; GGUF RAM 52–66% less; RTX 4070 Ti relevant

## Worth studying

- [AgentLens: Graph-guided Security Auditing for LLM-based Agents](https://arxiv.org/abs/2611.34380) — arXiv (2026-11-26): 44 validated vulnerabilities across 5 popular agent apps (24k+ stars each), 12 assigned CVEs; graph-guided approach finds 3.67× more than AgentFuzz. Practical auditing tool for red teamers targeting agent deployments.
- [Unsloth v0.1.925: Inkling 2 Mini fine-tuning at 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.925-beta) — Unsloth (2026-11-25): LoRA/QLoRA 1.8–3.1× faster on Kaggle 2×T4; Inkling 2 Mini decode 1.9× faster on 8–12 GB GPUs; fp8 diffusion base, GGUF RAM 52–66% less. Directly relevant for RTX 4070 Ti fine-tuning.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-11-30.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
