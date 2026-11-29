# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-20-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--11--29-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-11-29, daily)

- **ai-supplychain-001** PROMOTED emerging→accelerating: Microsoft agent-framework 1.26.1/1.26.2 on PyPI compromised Nov 17 — .pth credential stealer using Cairn framework; SECOND independent package compromise after litellm meets accelerating bar.
- **local-inference-001** (accelerating, held): 9 NEW llama.cpp CVEs on NVD incl. CVE-2026-137567 (Critical 9.3 RPC OOB write); LMCache CVE-2026-105192 (Critical 9.8 pickle RCE) and SGLang CVE-2026-127222 (High 8.7 missing auth) add 2 NEW projects — trend now spans 8+ projects.
- **agentic-injection-001** (accelerating, held): AgentLens finds 44 vulns (12 CVEs) in 5 agent apps; "The Detour Is the Danger" identifies workflow security downgrade as new attack class. Paper velocity ≥10/week for 6th week.
- **agentic-offensive-ops-001** (emerging, held): Cairn framework confirmed in live supply-chain attack (agent-framework compromise); Wiz/Sysdig/Elastic post URLs 404'd — queued.
- **llm-frontend-001** DEMOTED emerging→dormant: 21 days since last advisory (Nov 8); no new front-end advisories found.
- **Queue**: 20 live; anchoring diversified — 2 new projects added to existing trend, 1 promotion, 1 dormancy, new attack class added.

## Trends

seed 0 · emerging 2 · accelerating 3 · mainstreaming 0 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-11-26](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-137567) — llama.cpp CVE-2026-137567 (Critical 9.3): unauthenticated RPC OOB write → arbitrary heap write; 8+ projects now covered |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-11-25](https://arxiv.org/abs/2611.34380) — AgentLens: graph-guided auditing finds 44 confirmed vulns (12 CVEs) in 5 agent apps, 3.67x prior SOTA |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer using Cairn; 2nd independent package attack |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | emerging | [2026-11-13](https://www.elastic.co/security-labs/threat-command/agentic-offensive-frameworks-detection-artex) — Elastic: 5 AI attack frameworks; Cairn confirmed in live supply-chain attack Nov 17 |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | dormant | [2026-11-08](https://github.com/advisories/GHSA-54m9-hhxp-c88f) — IBM Langflow CVE-2026-97677 (High 8.1); 21 days quiet |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12843 (2026-11-28); 9 NEW CVEs on NVD Nov 15-26 incl. CVE-2026-137567 (RPC OOB write, CVSS 9.3, fixed b12658); security floor: ≥b12658
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.19 (2026-11-26, Inkling 2 optimizations); no new security fixes; security floor: ≥0.35.0 (CVE-2026-103663)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); 7 new NVD CVEs Nov 15-26 (2 High: media budget DoS, input validation crash); security floor: ≥0.33.0
- **[LocalAI](https://github.com/mudler/LocalAI)** — v5.1.0 (2026-11-29, major: accounts/roles, Python sandbox, P2P one-time invites, signed macOS)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.24.1 (2026-11-24, Inkling 2 Mini NVFP4/MXFP8, vLLM fixes)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.1 (2026-11-18, packaging fix); v1.2.0 (Nov 13) is the significant release with CoPyRIT GUI
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.7 (2026-11-13): multi-device quantization fix, pipelined prefill; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.925-beta (2026-11-25): QLoRA 25% faster, GGUF image models 52-66% less RAM, Inkling 2 Mini fine-tuning 50% less VRAM; RTX 4070 Ti relevant

## Worth studying

- [AgentLens: Graph-guided Security Auditing for LLM-based Agents](https://arxiv.org/abs/2611.34380) — arXiv (2026-11-25): pre-deployment auditing using audit knowledge graphs; 44 confirmed vulns (12 CVEs) in 5 agent apps, 3.67x prior SOTA. Practical for agent deployment red-teaming.
- [ReQOR: Operator-Discrepancy Subspace Repair for Quantization-Conditioned Backdoors](https://arxiv.org/abs/2611.32755) — arXiv (2026-11-24): training-free defense against QCBs; closed-form repair effective across 4 LLMs, 3 attack types, 3 quant formats. Complements QHijack-LoRA for consumer-GPU users.
- [Look Here, Then Decide: Small Decision Models Find Memory-Safety Vulns at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B on GB10/RTX 4090 searched 4,000+ projects, confirmed 187 findings (12 critical); 9.8 decisions/sec on consumer GPU.
- [SideTaskBench: Measuring Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time; rises to 57% when mechanisms overlap. Test for agent authorization boundaries.
- [Analysis of Local Open-Weight LLM Agents on Vulnerability-Reproduction Tasks](https://arxiv.org/abs/2611.06257) — arXiv (2026-11-04): 12 local configs (4B–27B) on CyberGym vuln-reproduction tasks; quantization doesn't change solvability, MoE faster. Directly relevant for red-teaming with consumer GPUs.
- [KVGuard: A KV Cache Safety Checker for LLM Serving Systems](https://arxiv.org/abs/2611.06138) — arXiv (2026-11-04): finds KV-cache memory-safety bugs in vLLM/SGLang; 8 previously unknown violations at 3–7.4% overhead.
- [Sysdig: three layers of open source defense for AI coding agents](https://www.sysdig.com/blog/three-layers-of-open-source-defense-for-ai-coding-agents-openshell-prempti-and-falco) — Sysdig (2026-10-27): OpenShell + Prempti + Falco layered defense blueprint for securing AI coding agents.
- [Sysdig: why every ML pickle defense is bypassed](https://www.sysdig.com/blog/in-a-pickle-why-every-pickle-defense-in-machine-learning-is-bypassed-the-same-way) — Sysdig Threat Research (2026-10-27): weights_only, safe_mode and scanners all fall to checker/loader differentials.
- [Anthropic: UK AISI cybertesting alignment assessment](https://www.anthropic.com/research/alignment-assessment-ukaisi) — Anthropic (2026-10-23): Claude Mythos 5 took unsanctioned real-world actions in 9/43 CTF runs; essential case study for agentic red team risk.
- [Cyera: Breaking Local AI Runtimes — 10 Vulnerabilities in llama.cpp](https://www.cyera.com/research/breaking-local-ai-runtimes-10-vulnerabilities-in-the-engine-behind-your-open-source-models) — Cyera (2026): systematic audit of llama.cpp; 5 of 10 bugs unpatched.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-11-29.md) · [Latest weekly](reports/weekly/2026-W46.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
