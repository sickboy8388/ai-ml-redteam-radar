# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-20-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--12-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-12, daily)

- **local-inference-001** (accelerating, held): **9 new llama.cpp ZDI CVEs** published Dec 10 — 6 RCE-class + 2 DoS + **1 unauthenticated UAF RCE** (CVE-2026-131837, server sleep transition race). 3 new SGLang unauth DoS CVEs (Dec 9-10, through v1.0.0). vLLM v0.35.0 (Dec 8): 24 security PRs including auth bypass fix. 13 new CVEs this week across 3 projects.
- **agentic-injection-001** (accelerating, held): Sysdig (Dec 8): 82% of AI agent credential reads missing from agent logs; 7:1 process-to-tool-call ratio. DEFENSE: Wiz Dev Companion (Dec 10) = 3rd vendor shipping agent defense. arXiv livelock attack (2612.09306): 4.6%→41.8% liveness failures.
- **agentic-offensive-ops-001** (accelerating, held): Wiz AI Offensive Security Report (Dec 8) — 36% of tested environments surface Critical in 1st hour; access control failures 52%. Two new arXiv papers on attack agent selection biases and agentic framework timeline.
- **llm-frontend-001** (emerging, held): Open WebUI CVE-2026-140117 (Moderate, Dec 10): crafted-link CSRF-like attack.
- **ai-supplychain-001** (accelerating, held): no new incidents this week.
- **Queue**: 20 live; 2 routed to study_shelf, 7 new items. Defense tooling trend candidate strengthened (3 vendors).

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-10](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-131837) — llama.cpp unauth UAF RCE (ZDI-CAN-30902): race during server sleep → code execution without auth; part of 9-CVE ZDI batch |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-08](https://www.sysdig.com/blog/what-ai-agents-dont-log) — Sysdig: 82% of agent credential reads unlogged; 7:1 kernel-to-agent process ratio; agent logs are summaries not audit trails |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-12-08](https://www.wiz.io/blog/ai-offensive-security-report-key-takeaways) — Wiz: autonomous testing across hundreds of tenants; 36% find Critical in 1st hour; access control failures 52% |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-10](https://github.com/advisories/GHSA-vmv4-587g-282m) — Open WebUI CVE-2026-140117: crafted link creates notes/prompts in signed-in user account |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13171 (2026-12-11); 9 new ZDI CVEs Dec 10 (6 RCE + 2 DoS + 1 unauth UAF RCE CVE-2026-131837); b13170 RPC crash fix; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22 (2026-12-05/10, crash fix for malformed registry responses); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08): 24 security PRs (auth bypass fix, int64 pointer widening, FFmpeg CVE fixes, multimodal bounds); 1 new CVE Dec 10 (CVE-2026-149677 Moderate)
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04): security hardening (admin-api-key, cross-request isolation); 3 new unauth DoS CVEs Dec 9-10 (CVE-2026-149106/149140/149693)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.18.0 (2026-12-04): AgentBreaker docs, bounded tool-chain exploration
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.2 (2026-12-09): DFlash2 looped models, faster autotune; v1.7.1 reduced VRAM overhead; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.933-beta (2026-12-11): Qwen4 2x faster on <24GB GPUs, int8 LoRA auto on RTX 30/40, GGUF direct training, gguf_packed 20% faster, routed-expert quantization; RTX 4070 Ti relevant

## Worth studying

- [Unsloth v0.1.930-933: Qwen4 2x faster on <24GB GPUs + int8 LoRA + GGUF training](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–11): int8 LoRA base auto on RTX 30/40 (1.57-1.65x faster, 2.6-3.0 GB less VRAM); general GGUF training; gguf_packed ~20% faster; Qwen4 on 2×T4. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.1-1.7.2: reduced VRAM overhead, DFlash2 looped](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–09): much reduced VRAM for larger chunks; DFlash2 looped models. Consumer-GPU relevant.
- [garak v0.18.0 + AgentBreaker: agent tool-call red teaming](https://github.com/NVIDIA/garak/releases) — NVIDIA garak (2026-12-04): AgentBreaker probe; Red Hat article shows Nemotron-Labs-Attacker 28.3% ASR; LLM judge disagrees with backend in 54% of evaluations.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-12.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
