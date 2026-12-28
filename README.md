# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-6741d9?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-1-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--28-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-28, daily)

- **agentic-injection-001** REACTIVATED dormant→**emerging**: arXiv 2612.31782 (Dec 19) — recovery-aware prompt injection survives conversation clearing, trace-based undo, and full snapshot restore (24-34% residual harm). AgentSafety-Papers tracker shows ~15 agent-security papers Dec 22-24; academic paper flow has resumed.
- **local-inference-001** (accelerating, held): llama.cpp b13734-b13743 (Dec 27-28, no security fixes). No new CVEs since W52 weekly.
- **agentic-offensive-ops-001** (mainstreaming, held): Wiz "Cyber Incident Velocity" (Dec 23) documents 4.5x IR surge → queued (stats-only, no new TTPs).
- **ai-supplychain-001** (emerging, held): PAJ pruning-activated jailbreak backdoors paper (Dec 23) → study_shelf.
- **llm-frontend-001** (emerging, held): No new advisories.
- **Queue**: 10 live (cap 25); 4 new items added.

## Trends

seed 0 · emerging 3 · accelerating 1 · mainstreaming 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations (ARTEX, CISA advisory, ATT&CK S9069)](TRENDS.md#trends) | mainstreaming | [2026-12-22](https://attack.mitre.org/software/S9069/) — MITRE ATT&CK S9069 catalogs ARTEX with 84 techniques; 4 govt agencies + ≥10 orgs |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-27](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-160148) — llama.cpp GGUF get_arr buffer overflow; 14 new CVEs in 2 weeks |
| [AI model & pipeline supply-chain attacks (PyMilvus, litellm, agent-framework)](TRENDS.md#trends) | emerging | [2026-12-22](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) — 3rd AI package compromise: PyMilvus 3.0.6 credential stealer via CI pipeline |
| [Self-hosted LLM front-end & gateway advisories (Langflow: ~100 CVEs in 2026)](TRENDS.md#trends) | emerging | [2026-12-17](https://corgea.com/research/langflow-57-cves-ibm-webhook-sandbox-rce-december-2026) — 57 new Langflow CVEs incl. 2 Critical 9.9 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | emerging | [2026-12-19](https://arxiv.org/abs/2612.31782) — Recovery-aware PI survives cleanup; 24-34% residual harm after full restore |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13743 (2026-12-28); 3 CVEs Dec 18–27 (RPC OOB r/w, GGUF buffer overflow); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); 4 CVEs Dec 14–27 + 2 older GHSAs (Dec 16); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 7 new CVEs incl. pickle RCE (CVE-2026-126021); 45+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): continued sysmem offloading and VRAM optimizations; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.942 (2026-12-24): Gemma 4 E4B on 8GB GPUs; RTX 4070 Ti relevant

## Worth studying

- [PAJ: Pruning Awakens the Jailbreak](https://arxiv.org/abs/2612.38785) — Fahoum et al. (2026-12-23): training-free supply-chain attack; dormant jailbreak activates when model is pruned; directly relevant for quantized consumer-GPU deployments. EACL 2027.
- [vLLM v0.36.0](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-25): continued security hardening; latest production inference server.
- [Unsloth v0.1.942: Gemma 4 E4B on 8GB GPUs](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-24): Gemma 4 E4B fits 8GB VRAM; RTX 30/40 LoRA speedups from v0.1.930 series.
- [ExLlamaV3 v1.7.6](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-25): sysmem offloading + VRAM reductions for consumer GPUs.
- [SGLang v1.0.1](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-25): hardened admin routes + Rust frontend GA; DeepSeek on 16GB GPU.
- [OWASP LLM Top 10 2026 + Agent Control Standard v0.1](https://genai.owasp.org/) — OWASP (2026): standards reference for LLM and agent security taxonomy.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-28.md) · [Latest weekly](reports/weekly/2026-W52.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
