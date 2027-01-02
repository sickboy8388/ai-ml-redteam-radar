# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-6741d9?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-1-e8590c?style=flat-square)
![emerging](https://img.shields.io/badge/emerging-3-228be6?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-13-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2027--01--02-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2027-01-02, daily)

- **agentic-injection-001** REACTIVATED dormant→**emerging**: arXiv cs.CR listing healed after 6+ weeks of 404; immediately surfaced 16+ on-axis papers. Reactivation evidence: "Two Parsers, One Tool Call" (2612.50997) — tool-call parsing differentials bypass governance in 14 agent frameworks; 9 bypasses found. Dormancy was a measurement artifact, not field dormancy.
- **local-inference-001** (accelerating, held): SGLang CVE-2026-15978 (Critical CVSS 9.1) — unauthenticated weight exfiltration AND weight tampering via serving endpoints. Qualitatively new: model theft via inference framework. llama.cpp b13895 (Jan 1).
- **agentic-offensive-ops-001** (mainstreaming, held): First CVEs in ARTEX itself (CVE-2026-162811/162830, Dec 31) — sandbox escape + credential exposure. Offensive framework now receiving vulnerability disclosures.
- **Blocker healed**: arXiv cs.CR recent listings back online; academic paper intake lane restored.
- **Queue**: 13 live items; 5 new added, 1 re-dated.

## Trends

seed 0 · emerging 3 · accelerating 1 · mainstreaming 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations (ARTEX, CISA advisory, ATT&CK S9069)](TRENDS.md#trends) | mainstreaming | [2026-12-22](https://attack.mitre.org/software/S9069/) — MITRE ATT&CK S9069 catalogs ARTEX; first CVEs in ARTEX itself (Dec 31) |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-30](https://github.com/advisories/GHSA-cpqq-22v3-2wfm) — SGLang Critical 9.1: unauthenticated weight exfiltration/tampering via serving endpoints |
| [AI model & pipeline supply-chain attacks (PyMilvus, litellm, agent-framework)](TRENDS.md#trends) | emerging | [2026-12-22](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) — 3rd AI package compromise: PyMilvus 3.0.6 credential stealer via CI pipeline |
| [Self-hosted LLM front-end & gateway advisories (Langflow: ~100 CVEs in 2026)](TRENDS.md#trends) | emerging | [2026-12-17](https://corgea.com/research/langflow-57-cves-ibm-webhook-sandbox-rce-december-2026) — 57 new Langflow CVEs incl. 2 Critical 9.9 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | emerging | [2026-12-31](https://arxiv.org/abs/2612.50997) — "Two Parsers, One Tool Call": governance layer parsing differentials bypass agent policy in 14 frameworks |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13895 (2027-01-01); b13885 hardening (audio_max_seconds limit); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); CVE-2026-15978 (Critical 9.1, weight exfil/tamper) fixed in 1.0.0; 45+ GHSAs total
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.8.0 (2027-01-02): major version bump; consumer-GPU relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.945 (2026-12-31): Qwen4 131K on 12GB GPUs; GGUF safety scanner (v0.1.944); RTX 4070 Ti relevant

## Worth studying

- [Unsloth v0.1.945: Qwen4 131K on 12GB GPUs + GGUF Safety Scanner](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-31): 131K context on 12GB NVIDIA; GGUF safety scanner checks templates; Dynamic v3.5 quants.
- [ExLlamaV3 v1.8.0](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2027-01-02): major version bump from v1.7.6; consumer-GPU relevant.
- [vLLM v0.36.0](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-25): continued security hardening; latest production inference server.
- [SGLang v1.0.1](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-25): hardened admin routes; fixes Critical weight exfiltration CVE-2026-15978; DeepSeek on 16GB GPU.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2027-01-02.md) · [Latest weekly](reports/weekly/2026-W52.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
