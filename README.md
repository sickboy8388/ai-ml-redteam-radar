# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--01-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-01, daily)

- **llm-frontend-001** (emerging, held): DORMANCY AVERTED — 7 new LiteLLM GHSAs (Nov 23-24) including 2 High RCE-class: MCP command injection (CVE-2026-136535, CVSS 7.2) and pass-through endpoint code injection (CVE-2026-136539, CVSS 7.2). First MCP-specific CVE in a gateway product.
- **agentic-injection-001** (accelerating, held): arXiv Nov 30 listing carries 19+ on-axis papers. SCAN-MCP analyzes 10,121 MCP servers finding 27,123 issues; "Denial to Detour" shows recovery hints enable 46-100% authorization bypass without an attacker. Defense research matures: DefenseComposer achieves 0.0% ASR, Argus eBPF defense blocks 74.1%.
- **local-inference-001** (accelerating, held): 2 new llama.cpp NVD CVEs (low severity, local), 1 new vLLM CVE (moderate). llama.cpp b12887, ExLlamaV3 v1.6.8, Ollama v0.40.20-rc0.
- **ai-supplychain-001** (accelerating, held): no new evidence this run.
- **agentic-offensive-ops-001** (emerging, held): Wiz Workstation Sensor enters public preview (agentic endpoint security); Wiz "In The Wild" / "Intent IDs" posts still unreachable.
- **Queue**: 19 live; 4 new items (Apiiro Claude Code secret leak, Wiz Workstation Sensor, promptfoo 0.126.0, DefenseComposer).

## Trends

seed 0 · emerging 2 · accelerating 3 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-11-26](https://nvd.nist.gov/vuln/detail/CVE-2026-137567) — llama.cpp RPC server OOB write (CVSS4 9.3 CRITICAL): unauthenticated heap write via zero-element tensors; b11450–b12658 |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-11-27](https://arxiv.org/abs/2611.37500) — "From Denial to Detour": recovery hints in LLM agent error messages enable 46–100% authorization bypass across 9 models without an attacker |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-11-24](https://github.com/advisories/GHSA-r292-cv88-8fr7) — LiteLLM CVE-2026-136535 (High 7.2): MCP command injection → RCE via unsanitized MCP stdio config |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | emerging | [2026-11-13](https://www.elastic.co/security-labs/threat-command/agentic-offensive-frameworks-detection-artex) — Elastic Security Labs: 5 AI attack frameworks analyzed; ARTEX attributed to Storm-0940; GTIG+Mandiant confirmed in IR |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12887 (2026-12-01); security: ZDI RCE trio (CVE-2026-126974/126975/126976, Nov 18) + RPC CRITICAL (CVE-2026-137567, Nov 26) + 2 low-severity local CVEs (Nov 29); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.20-rc0 (2026-11-28); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); CVE-2026-139818 (Moderate, Nov 30, fixed 0.34.1rc0); security floor: ≥0.31.0 (CVE-2026-114053 code injection)
- **[SGLang](https://github.com/sgl-project/sglang)** — 45+ GHSAs incl. 2 Critical; CVE-2026-127222 missing-auth LoRA endpoint (Nov 18)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening, redirect hop validation)
- **[LiteLLM](https://github.com/BerriAI/litellm)** — 7 new GHSAs Nov 23-24 incl. 2 High RCE (MCP command injection CVE-2026-136535, pass-through code injection CVE-2026-136539)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.126.0 (2026-11-18); credential redaction improvements, full-repo code scans
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Inkling2 594B/17B-active, LFM3-VL, ExportedModel API, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring, Operations & Findings
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.8 (2026-12-01): improved CPU offloading, optimizations; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.926-beta (2026-11-30): MoE LRU offloading for <16GB GPUs, improved LoRA/GGUF/quantization; RTX 4070 Ti relevant

## Worth studying

- [Argus: Kernel-Layer Runtime Defense for LLM Agents via eBPF](https://arxiv.org/abs/2611.36530) — arXiv (2026-11-26): eBPF-based defense attaches to agent processes without code changes; contain-and-continue isolates offending subprocesses; 74.1% mean blocking rate. Practical for anyone running coding agents on Linux.
- [MAP: Remapping Runtime Intent in Database-Backed MCP Servers](https://arxiv.org/abs/2611.35948) — arXiv (2026-11-26): 81.5% of 254 public DB MCP servers over-privileged, 18.1% hardcode credentials; runtime privilege enforcement at 28µs overhead. Essential for anyone exposing databases via MCP.
- [Unsloth v0.1.924: Inkling 2 Mini fine-tuning at 50% less VRAM](https://github.com/unslothai/unsloth/releases/tag/v0.1.924-beta) — Unsloth (2026-11-24): LoRA/QLoRA on Kaggle 2×T4; 17.5 GB q4_k_m GGUF export; FlexAttention 15% faster on Ampere+. Directly relevant for RTX 4070 Ti fine-tuning.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-01.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
