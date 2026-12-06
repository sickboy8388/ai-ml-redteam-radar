# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-4-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--06-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-06, daily)

- **agentic-offensive-ops-001** PROMOTED emerging→accelerating: Wiz "In The Wild" (Nov 23) and "Intent IDs" (Nov 25) now opened with correct slugs — ARTEX-Harvester campaign across 12+ orgs, 1,400+ exposed ARTEX consoles, Black October tripled. Elastic agent-framework PyPI post adds 3rd independent org.
- **llm-frontend-001** (emerging, dormancy AVERTED): Langflow Dec 3 batch — 268 new advisories including 3 MCP-specific High flaws (tool-call auth bypass, MCP endpoint SSRF, tool-listing). Largest single-project disclosure in radar history.
- **local-inference-001** (accelerating, held): vLLM CVE-2026-145037 (High) chat template validation bypass via /v1/systemone. llama.cpp b13024, Ollama v0.40.21, LocalAI v5.2.0. SGLang at 48+ GHSAs including 3 Critical.
- **agentic-injection-001** (accelerating, held): arXiv Dec 4 listing carries ≥15 on-axis papers — OverReach MCP over-reach permissions (10/10 disclosure), PrismGuard 91% F1 defense, PvP 91.7% TPR tool-poisoning detection, SoK with 39 guardrail gaps. Paper velocity ≥10/week for 6th consecutive week.
- **ai-supplychain-001** (accelerating, held): Elastic independently analyzed agent-framework compromise (3rd org after Wiz, Microsoft). garak v0.18.0 ships NVIDIA × Microsoft risk taxonomy.
- **Queue**: 19 live; 2 items resolved (Wiz posts opened), 5 new items added.

## Trends

seed 0 · emerging 1 · accelerating 4 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-04](https://github.com/advisories/GHSA-ghj5-7hx8-v4wp) — vLLM CVE-2026-145037 (High): chat template validation bypass via /v1/systemone chat_template_kwargs; untrusted templates replace operator-pinned system blocks |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-04](https://arxiv.org/abs/2612.04826) — OverReach: permitted MCP tool calls return/change data beyond the grant; 10/10 cross-user disclosure on Gitea |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-18](https://www.elastic.co/security-labs/threat-command/we-caught-the-agent-framework-pypi-compromise-six-minutes-after-it-published) — Elastic: caught agent-framework 1.26.1 in 6 min; 3rd independent analysis of PyPI compromise |
| [Autonomous AI-agent offensive operations & LLMjacking (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | accelerating | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: ARTEX/Cairn log artifacts as detection technique; 1,400+ exposed ARTEX consoles |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories/GHSA-mh7g-pmw7-65vw) — IBM Langflow CVE-2026-128867 (High 8.8): MCP tool-call interface auth bypass → code execution; part of 268-advisory batch |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13024 (2026-12-06); security: ZDI RCE trio (CVE-2026-126974/126975/126976, Nov 18) + RPC CRITICAL (CVE-2026-137567, Nov 26); b13006 OOB read fix; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.21 (2026-12-04); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16); new: CVE-2026-145037 (High, chat template bypass, Dec 4); 7+ new CVEs Nov-Dec 2026; security floor: ≥0.34.0
- **[SGLang](https://github.com/sgl-project/sglang)** — 48+ GHSAs incl. 3 Critical (CVE-2026-93088 unauth RCE, CVE-2026-111391 code injection, CVE-2026-93034 ZMQ RCE)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v5.2.0 (2026-12-05): desktop app, Sandbox (no-network default), multi-step Agent automations, P2P
- **[garak](https://github.com/NVIDIA/garak)** — v0.18.0 (2026-12-04): technique/intent taxonomy (NVIDIA × Microsoft risk), PDF injection probes, agent_breaker
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026), open-source maintained
- **[transformers](https://github.com/huggingface/transformers)** — v5.26.0 (2026-12-04, Qwen4, Ergo 1.1T MoE, Flash Attention by default); v5.25.1 control-token sanitization in chat templates
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.1 (2026-11-18, packaging fix); v1.2.0 (Nov 13): CoPyRIT GUI, GOAT/A2A/HackAPrompt targets
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.0 (2026-12-04): Qwen4 support, improved dense prefill, ROCm regression fix
- **[Unsloth](https://unsloth.ai)** — v0.1.929-beta (2026-12-04): Qwen4-35B-A3B at ~9.3 GB; LoRA on GGUF; FP8 fine-tuning on RTX 40; adamw_4bit (1.06 bytes/element); 2x MoE perf on GPUs <16 GB

## Worth studying

- [garak v0.18.0: Technique & Intent Taxonomy](https://github.com/NVIDIA/garak/releases/tag/v0.18.0) — NVIDIA garak (2026-12-04): probes tagged against NVIDIA × Microsoft enterprise risk taxonomy; technique/intent heatmap in reports; PDF injection, agent_breaker probes. Essential upgrade for LLM red-team scans.
- [Unsloth v0.1.927-929: Qwen4 at 9.3 GB, LoRA on GGUF, FP8 on RTX 40](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-04): Qwen4-35B-A3B smallest quant at ~9.3 GB; train LoRA directly on GGUF; FP8 fine-tuning on RTX 40; 2x MoE perf on GPUs under 16 GB. Directly relevant for RTX 4070 Ti.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): production rules for coding agents, MCP threats, secrets in prompts, model key theft, LLMjacking; System 1 PI classifiers; MITRE ATLAS mappings.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-06.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
