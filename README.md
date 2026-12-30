# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-6741d9?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-1-e8590c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-10-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--30-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-30, daily)

- **llm-frontend-001** (emerging, held): **Single-project dependency BROKEN** — LiteLLM advisory batch discovered: 18+ GHSAs in Dec 2026 including Critical CVE-2026-145672 (CVSS4 10.0, unauthenticated file read → master key exfiltration) and MCP command injection RCE (CVE-2026-136535, ZDI-26-1031). Now 2 projects with Critical-class advisories (Langflow + LiteLLM).
- **local-inference-001** (accelerating, no change): llama.cpp b13810 (Dec 29); b13808 tightens prompt cache permissions to 0600. No new CVEs.
- First daily run since scheduler outage began (~Aug 2026, 14+ weeks).

## Trends

seed 0 · emerging 2 · accelerating 1 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations (ARTEX, CISA advisory, ATT&CK S9069)](TRENDS.md#trends) | mainstreaming | [2026-12-22](https://attack.mitre.org/software/S9069/) — MITRE ATT&CK S9069 catalogs ARTEX with 84 techniques; 4 govt agencies + ≥10 orgs |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-27](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-160148) — llama.cpp GGUF get_arr buffer overflow; 14 new CVEs in 2 weeks |
| [AI model & pipeline supply-chain attacks (PyMilvus, litellm, agent-framework)](TRENDS.md#trends) | emerging | [2026-12-22](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) — 3rd AI package compromise: PyMilvus 3.0.6 credential stealer via CI pipeline |
| [Self-hosted LLM front-end & gateway advisories (Langflow + LiteLLM)](TRENDS.md#trends) | emerging | [2026-12-20](https://github.com/advisories/GHSA-qwjr-vrvc-999g) — LiteLLM CVE-2026-145672 Critical 10.0: unauthenticated file read → master key exfil; 18+ GHSAs in Dec |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | dormant | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; 27 days without new evidence |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13810 (2026-12-29); b13808 prompt cache permissions hardened (0600); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); 4 new CVEs Dec 14–27; security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 7 new CVEs incl. pickle RCE (CVE-2026-126021); 45+ GHSAs total
- **[LiteLLM](https://github.com/BerriAI/litellm)** — 18+ GHSAs in Dec 2026; Critical CVE-2026-145672 (10.0); MCP RCE CVE-2026-30623 + CVE-2026-136535
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.27.1 (2026-12-11)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): sysmem offloading + VRAM optimizations; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.943-beta (2026-12-28): Dynamic v3.5 + Qwen4-35B-A3B on 12GB RTX 40; GRPO 46% faster

## Worth studying

- [Unsloth v0.1.943-beta: Dynamic v3.5 + Qwen4-35B-A3B](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-28): Dynamic v3.5 GGUFs; Qwen4-35B-A3B 1.3–1.7x faster on 12GB RTX 40 cards; GRPO 46% faster. RTX 4070 Ti relevant.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-30.md) · [Latest weekly](reports/weekly/2026-W52.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
