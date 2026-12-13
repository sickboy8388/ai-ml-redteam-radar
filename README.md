# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--13-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-13, daily)

- **local-inference-001** (accelerating, held): **RECORD** 18 new CVEs in 1 week across 4 projects. 9 llama.cpp ZDI CVEs (Dec 10) incl. no-auth server UAF RCE (CVE-2026-131837). 4 LMDeploy CVEs. 4 SGLang CVEs incl. missing auth in Mori backend. vLLM v0.35.0 (24 security PRs, auth bypass fix). SGLang v1.0.0 (admin-api-key hardening).
- **ai-supplychain-001** DORMANT: 26 days since last evidence (Nov 17 agent-framework compromise). Attack class active — vendors building defenses — but no new compromise to cite.
- **llm-frontend-001** (emerging, held): Open WebUI CVE-2026-140117 (crafted link injects notes/prompts in user account).
- **agentic-injection-001** (accelerating, held): no new evidence; Sysdig logging gaps (82% credential reads missed) and MCP forensic visibility paper queued.
- **agentic-offensive-ops-001** (accelerating, held): Wiz AI Offensive Security Report queued (defensive testing telemetry).
- **Queue**: 19 live (+7, 2 resolved).

## Trends

seed 0 · emerging 1 · accelerating 3 · mainstreaming 0 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-12](https://github.com/advisories/GHSA-qmmw-c72p-pcmh) — SGLang missing auth in Mori disaggregation backend; part of 18-CVE weekly batch (record) across llama.cpp/vLLM/SGLang/LMDeploy |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls (permission gating, provenance) reduce to 11% |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: harness-leaked counters in victim logs enable cross-campaign linking; FBI FLASH confirms ARTEX as active threat |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-10](https://github.com/advisories?query=open-webui+published%3A%3E2026-12-06) — Open WebUI CVE-2026-140117: crafted link creates attacker-chosen notes/prompts in signed-in user's account |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 26 days quiet, dormancy threshold exceeded |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13171 (2026-12-11); **9 new ZDI CVEs Dec 10** (CVE-2026-131828–131837) incl. no-auth server UAF RCE; security floor: ≥b13006 (Vulkan OOB fix)
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22 (2026-12-05, malformed registry crash fix); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08, **24 security PRs** incl. --root-path auth bypass fix, media validation); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04, admin-api-key separation); **4 new CVEs Dec 9–12** (missing auth, DoS ×2, input validation)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.3 (2026-12-12): reduced VRAM for MLA cache, sysmem offloading for QSA/DSA; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.934-beta (2026-12-12): auto int8 base for RTX 40/30 (1.65x faster LoRA, 29% less VRAM), GGUF disk spill for large models on small GPUs; RTX 4070 Ti relevant

## Worth studying

- [Unsloth v0.1.930–934: auto int8 for RTX 40, GGUF disk spill](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–12): auto int8 base for RTX 40/30 gives 1.65x faster LoRA + 29% less VRAM; GGUF spill to disk trains Qwen4-35B-A3B on Colab T4; 5x default LR change. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.1–1.7.3: reduced VRAM, sysmem offloading](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–12): reduced VRAM for MLA cache, sysmem offloading for QSA/DSA, DFlash2 for looped models. Consumer-GPU relevant.
- [MCP forensic visibility: what traces do agent attacks leave?](https://arxiv.org/abs/2612.02513) — arXiv (2026-11-30): 420 attacks, 7 models; agent logs missed 119/120 exfiltrations; kernel audit caught all. Essential for red teamers.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-13.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
