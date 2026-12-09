# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-21-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--09-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-09, daily)

- **local-inference-001** (accelerating, held): vLLM v0.35.0 (Dec 8) ships 24 security PRs — auth bypass, path traversal, CUDA pointer overflow, 18+ DoS mitigations. SGLang v1.0.0 (Dec 4) separates admin keys and isolates cross-request data in speculative decoding. llama.cpp b13098 (Dec 9).
- **agentic-injection-001** (accelerating, held): arXiv Dec 7-8 listing carries 8+ on-axis papers — SRGuard drops ASR to 0.8-3.5% (vs 14-30% StepGuard). Sysdig "What AI agents don't log" (Dec 8): 82% of credential reads unlogged by agents.
- **ai-supplychain-001** (accelerating, held): arXiv 2612.13071 (Dec 8) — importance-matrix attack recovers 18-46% of unlearned behavior via llama.cpp quantization manipulation. Novel vector, queued.
- **agentic-offensive-ops-001** (accelerating, held): arXiv 2612.11607 (Dec 7) — systematic timeline of 51 agentic offensive framework events; government alert lag dropped from ~1 year to ~5 weeks.
- **llm-frontend-001** (emerging, held): no new advisories after Dec 3. Next dormancy threshold: Dec 24.
- **Queue**: 21 live (+4, 2 routed to study_shelf).

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-08](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) — vLLM v0.35.0: 24 security PRs (auth bypass, path traversal, CUDA int64 overflow, media budget DoS mitigations); SGLang v1.0.0 admin key separation |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-08](https://arxiv.org/abs/2612.12436) — SRGuard: Qwen3-8B LoRA auditor drops indirect PI ASR to 0.8–3.5% across AgentDojo/AgentDyn (vs 14–30% StepGuard); withstands 5 adaptive attacks |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-12-08](https://arxiv.org/abs/2612.13071) — Importance-matrix attack recovers 18-46% of unlearned behavior in llama.cpp Q4_K_M quantization; novel supply-chain vector targeting local-model pipeline |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: harness-leaked counters in victim logs enable cross-campaign linking; arXiv timeline paper covers 51 events 2024-2026 |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution; fix 1.13.1 |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13098 (2026-12-09); b13095 fixes RPC crash on server disconnect; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.21 (2026-12-04); v0.40.22-rc1 pre-release (Dec 5, no security changes); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08): 24 security PRs (auth bypass, path traversal, CUDA pointer overflow, FFmpeg CVE fixes, 18+ DoS mitigations); security floor: ≥0.35.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04): admin key separation, credential log exclusion, cross-request data isolation, early malformed-request rejection
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.1 (2026-12-07): reduced VRAM overhead, Windows CPU kernels via Clang, tensor-parallel fixes; consumer-GPU relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.931-beta (2026-12-08): INT8 base LoRA (1.65x faster, 29% less VRAM on RTX 40), Qwen4 MTP 3-token drafting, 8-bit momentum; RTX 4070 Ti relevant

## Worth studying

- [Importance-Matrix Control and Recovery of Unlearned Behavior in llama.cpp](https://arxiv.org/abs/2612.13071) — arXiv (2026-12-08): attacker manipulates importance matrix during GGUF quantization to recover 18-46% of unlearned behavior at Q4_K_M; novel supply-chain vector targeting the local-model pipeline.
- [Agentic Offensive Frameworks Timeline 2024-2026](https://arxiv.org/abs/2612.11607) — arXiv (2026-12-07): 51 events; lag from framework naming to government alert dropped from ~1 year to ~5 weeks; open dataset.
- [Unsloth v0.1.931: INT8 base LoRA + Qwen4 MTP 3-token drafting](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-08): INT8 base LoRA 1.65x faster with 29% less VRAM on RTX 40; Qwen4 MTP drafting 269→298 tok/s; 8-bit momentum -15.5% peak memory. RTX 4070 Ti relevant.
- [ExLlamaV3 v1.7.1: reduced VRAM overhead](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07): reduced VRAM with larger chunks, Clang CPU kernels, tensor-parallel fixes.
- [FBI FLASH on ARTEX: AI agent offensive framework as active threat](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; Chinese models dominant; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, LLMjacking; System 1 PI classifiers; MITRE ATLAS mappings.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-09.md) · [Latest weekly](reports/weekly/2026-W49.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
