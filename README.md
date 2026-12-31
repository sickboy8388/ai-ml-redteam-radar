# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-6741d9?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-1-e8590c?style=flat-square)
![emerging](https://img.shields.io/badge/emerging-3-2f9e44?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-8-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--31-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-31, daily)

- **agentic-injection-001** REACTIVATED dormant→**emerging**: SRGuard paper (arXiv 2612.12436, Dec 8) found via web search fallback — IPI defense with 0.8–2.3% ASR, outperforms all prior guards. Evidence was within dormancy window but missed due to arXiv 404 blocker.
- **agentic-offensive-ops-001** (mainstreaming, held): ARTEX framework itself disclosed 2 CVEs (Dec 30-31) — sandbox bypass + credential exposure, fixed v0.7.3. The offensive tool now has its own responsible disclosure process.
- **ai-supplychain-001** (emerging, held): Open Interpreter CI compromise (Dec 22, THN article opened) = 4th AI tooling pipeline attack in 2 months. 22 CI secrets targeted, production release env reached.
- **local-inference-001** (accelerating, held): llama.cpp b13843-b13852 (Dec 30-31, routine dev). NVD sweeps clean — no new CVEs.
- **llm-frontend-001** (emerging, held): No new advisories. Dormancy watch: 7 days to threshold.
- **Queue**: 8 live (from 8 prior + 1 routed + 3 added).
- **Study picks**: SRGuard (best-in-class IPI defense), Unsloth v0.1.944 (RTX 40 GRPO 46% faster, AMD support).

## Trends

seed 0 · emerging 3 · accelerating 1 · mainstreaming 1 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Autonomous AI-agent offensive operations (ARTEX, CISA advisory, ATT&CK S9069)](TRENDS.md#trends) | mainstreaming | [2026-12-22](https://attack.mitre.org/software/S9069/) — MITRE ATT&CK S9069 catalogs ARTEX with 84 techniques; ARTEX v0.7.3 patches own CVEs |
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-27](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-160148) — llama.cpp GGUF get_arr buffer overflow; NVD clean since Dec 27 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | emerging | [2026-12-08](https://arxiv.org/abs/2612.12436) — SRGuard: 0.8–2.3% ASR IPI defense, outperforms CaMeL/DRIFT/Progent; reactivated from dormant |
| [AI model & pipeline supply-chain attacks (PyMilvus, litellm, agent-framework)](TRENDS.md#trends) | emerging | [2026-12-22](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html) — 4th AI tooling pipeline attack: Open Interpreter CI secrets theft |
| [Self-hosted LLM front-end & gateway advisories (Langflow: ~100 CVEs in 2026)](TRENDS.md#trends) | emerging | [2026-12-17](https://corgea.com/research/langflow-57-cves-ibm-webhook-sandbox-rce-december-2026) — 57 new Langflow CVEs; dormancy watch (7 days) |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13852 (2026-12-31); routine dev (SYCL, Vulkan, Granite Docling V2); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.26 (2026-12-24); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.36.0 (2026-12-25); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.1 (2026-12-22); 45+ GHSAs total incl. pickle RCE
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.6 (2026-12-25): continued sysmem offloading and VRAM optimizations; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.944-beta (2026-12-30): Qwen4-35B-A3B GGUFs, RTX 40 GRPO 46% faster, AMD RX 9060 XT at half memory; RTX 4070 Ti relevant

## Worth studying

- [SRGuard: Step-by-Step Reasoning Guard Against IPI](https://arxiv.org/abs/2612.12436) — arXiv (2026-12-08): Qwen3-8B LoRA auditor with deterministic provenance check; best-in-class IPI defense for tool-using agents.
- [Unsloth v0.1.944-beta](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-30): Qwen4-35B-A3B GGUFs, RTX 40 GRPO 46% faster, AMD RX 9060 XT at half memory.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-31.md) · [Latest weekly](reports/weekly/2026-W52.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
