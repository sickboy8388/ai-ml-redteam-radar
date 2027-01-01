# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-6741d9?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-1-e8590c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2027--01--01-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2027-01-01, daily)

- **First daily sweep in 56 days** — scheduler outage partially resolved; full lane check executed.
- **local-inference-001** (accelerating, held): llama.cpp v1.3.0 (Dec 31, major version with GGUF parser hardening). SGLang 2 newly GHSA-reviewed CVEs Dec 30 (Critical weight exfiltration + High API key leak).
- **agentic-offensive-ops-001** (mainstreaming, held): ARTEX v0.7.3 fixes 2 CVEs + 10 GHSAs (Dec 30-31). Framework now has its own CVE/advisory cycle.
- **Defense-tooling candidate strengthened**: DeepMind "Security Oversight Agent" (Dec 21) = 5th org with production AI-agent defense (after Elastic, Wiz, Sysdig, Sophos).
- **1b axis**: Unsloth v0.1.945 — Qwen4 131K on 12GB GPUs, Dynamic v3.5 GGUFs, GGUF safety scanner.
- **Queue**: 10 live (from 8); 1 verified/updated, 1 re-dated, 2 new added.

## Trends

seed 0 · emerging 2 · accelerating 1 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations (ARTEX, CISA advisory, ATT&CK S9069)](TRENDS.md#trends) | mainstreaming | [2026-12-31](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-162811) — ARTEX v0.7.3 fixes sandbox bypass + credential exposure CVEs; framework has its own CVE cycle |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-31](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) — llama.cpp v1.3.0 major version with GGUF parser hardening; SGLang weight exfil CVE GHSA-reviewed |
| [AI model & pipeline supply-chain attacks (PyMilvus, litellm, agent-framework)](TRENDS.md#trends) | emerging | [2026-12-22](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) — 3rd AI package compromise: PyMilvus 3.0.6 credential stealer via CI pipeline |
| [Self-hosted LLM front-end & gateway advisories (Langflow: ~100 CVEs in 2026)](TRENDS.md#trends) | emerging | [2026-12-17](https://corgea.com/research/langflow-57-cves-ibm-webhook-sandbox-rce-december-2026) — 57 new Langflow CVEs incl. 2 Critical 9.9 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | dormant | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; 29 days without new evidence |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — v1.3.0 / b13880 (2027-01-01); major version: GGUF duplicate tensor rejection, secure disk cache; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 2 newly reviewed CVEs Dec 30 (Critical weight exfil + High API key leak); 47+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.27.1 (2026-12-11); Radeon AI Pro R9700 CI in v5.26.0, MXFP4 on CPU/XPU in v5.27.0
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): continued sysmem offloading and VRAM optimizations; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.945 (2026-12-31): Qwen4 131K on 12GB GPUs, Dynamic v3.5 GGUFs, GGUF safety scanner; RTX 4070 Ti relevant

## Worth studying

- [llama.cpp v1.3.0](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) — llama.cpp (2026-12-31): major version; GGUF duplicate tensor rejection, secure disk cache. First v1.x numbered release.
- [Unsloth v0.1.945: Qwen4 131K on 12GB + GGUF safety scanner](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-31): Qwen4 131K context on 12GB; Dynamic v3.5 GGUFs; GRPO 26-46% faster; GGUF safety scanner. RTX 4070 Ti relevant.
- [vLLM v0.36.0](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-25): continued security hardening; latest production inference server.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2027-01-01.md) · [Latest weekly](reports/weekly/2026-W52.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
