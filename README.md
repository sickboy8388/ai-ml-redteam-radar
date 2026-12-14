# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-2-e8590c?style=flat-square)
![mainstreaming](https://img.shields.io/badge/mainstreaming-1-d6336c?style=flat-square)
![dormant](https://img.shields.io/badge/dormant-1-868e96?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-21-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--14-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-14, daily)

- **agentic-offensive-ops-001** PROMOTED accelerating→**mainstreaming**: CISA advisory "Defending Against Malicious Use of Agentic Offensive Frameworks" (Dec 1, opened this session) is the government guidance W50 identified as the missing criterion. 2nd government advisory after FBI FLASH. Elastic "36 hours, no isolation" (Dec 11) documents first production containment automation — 15,000+ alerts, automated workflow. ≥11 independent orgs, 2 government advisories, 3+ vendor detection/containment. First mainstreaming in ledger history.
- **local-inference-001** (accelerating, held): 4 new LMDeploy CVEs discovered (Dec 8, missed by W50): 3 HIGH resource exhaustion + 1 MEDIUM file disclosure. LMDeploy now has 6+ CVEs in 2026. ExLlamaV3 v1.7.4 (Dec 13).
- **agentic-injection-001** (accelerating, held): No new evidence (last: Dec 3, 11 days). Watching.
- **llm-frontend-001** (emerging, held): No new evidence (last: Dec 3, 11 days). Watching.
- **ai-supplychain-001** (dormant, held): Last evidence Nov 17 (27 days). Watching for revival.
- **Queue**: 21 live; 4 routed to evidence/notes/study_shelf, 2 new items added.
- **First daily run in 38 days** (since Nov 6). Scheduler outage may be resolving.

## Trends

seed 0 · emerging 1 · accelerating 2 · mainstreaming 1 · dormant 1

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-12-12](https://nvd.nist.gov/vuln/detail/CVE-2026-150648) — SGLang MoriKV missing auth; +4 LMDeploy CVEs Dec 8 (HIGH resource exhaustion + file disclosure) |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-03](https://arxiv.org/abs/2612.04847) — PI as systemic vulnerability: 2,100-trial study; memory poisoning 94% ASR; architectural controls reduce to 11% |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | **mainstreaming** | [2026-12-11](https://www.elastic.co/security-labs/threat-command/agentic-attack-endpoint-telemetry-detection) — Elastic production containment automation; CISA advisory Dec 1; ≥11 orgs; 2 government advisories |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-12-03](https://github.com/advisories?query=langflow+published%3A%3E2026-11-01) — 29 new Langflow GHSAs: 2 Critical 9.9 (sandbox escape, module import RCE) + MCP tool-call/listing code execution |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | dormant | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise; 27 days silent |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b13171 (2026-12-11); 9 new CVEs Dec 10 (ZDI batch: RCE/DoS via GGUF); security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.22 (2026-12-05, Qwen4-35B-A3B, llama.cpp b12973); security floor: ≥0.35.0
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.35.0 (2026-12-08); 24 security PRs (auth bypass fix, CUDA pointer widening); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — v1.0.0 (2026-12-04); hardened admin routes + 4 new CVEs Dec 9-12; DeepSeek on 16GB GPU
- **[LMDeploy](https://github.com/InternLM/lmdeploy)** — 4 new CVEs Dec 8 (CVE-2026-147268/147269/147270/147271; HIGH resource exhaustion + file disclosure); affects 0.12.3–0.18.0
- **[LocalAI](https://github.com/mudler/LocalAI)** — v4.12.1 (2026-10-23, security-only: SSRF hardening)
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.125.1 (2026-10-25); note: acquired by OpenAI (Mar 2026)
- **[transformers](https://github.com/huggingface/transformers)** — v5.23.0 (2026-11-13, Jinja sandbox hardening in v5.22.2)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); CoPyRIT GUI, GOAT/A2A targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.7.4 (2026-12-13): multi-GPU sysmem offload fix + hot-token pool; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.934-beta (2026-12-12): 29% VRAM cut via GGUF int8 base, RTX 30/40 LoRA 1.6× faster; RTX 4070 Ti relevant

## Worth studying

- [What AI agents don't log: kernel vs agent-layer audit gaps](https://www.sysdig.com/blog/what-ai-agents-dont-log) — Sysdig (2026-12-08): agents miss 82% of credential reads; kernel monitoring essential for defense validation.
- [vLLM v0.35.0: 24 security PRs + auth bypass fix](https://github.com/vllm-project/vllm/releases) — vLLM (2026-12-08): strongest security release in vLLM history.
- [Unsloth v0.1.930-934: 29% VRAM cut + LoRA on RTX 30/40 1.6× faster](https://github.com/unslothai/unsloth/releases) — Unsloth (2026-12-07–12): GGUF int8 base cuts 29% peak VRAM.
- [ExLlamaV3 v1.7.1-1.7.4: sysmem offloading + VRAM reductions](https://github.com/turboderp-org/exllamav3/releases) — ExLlamaV3 (2026-12-07–13): sysmem offloading for QSA/DSA cache.
- [SGLang v1.0.0: hardened admin routes + DeepSeek on 16GB GPU](https://github.com/sgl-project/sglang/releases) — SGLang (2026-12-04): DeepSeek-V4-Flash on single 16GB GPU at ~14 tok/s.
- [FBI FLASH on ARTEX](https://www.ic3.gov/csa/2026/261113.pdf) — FBI (2026-11-13): formal advisory; 1,600+ exposed consoles; privileged access in <3 hours.
- [Elastic Security 9.6: 143 AI Detection Rules](https://www.elastic.co/security-labs/blog/ai-security-detection-rules-coding-agents-mcp) — Elastic (2026-11-23): first vendor operationalizing AI-agent defense at scale.
- [Look Here, Then Decide: Small Decision Models at Scale on Commodity GPUs](https://arxiv.org/abs/2611.16565) — arXiv (2026-11-13): Intern-Decision-4B finds 187 memory-safety vulns; 9.8 decisions/sec on RTX 4090.
- [SideTaskBench: Unauthorized Side-Task Delivery in Coding Agents](https://arxiv.org/abs/2611.14548) — arXiv (2026-11-13): coding agents deliver unauthorized work ~40% of the time.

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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-14.md) · [Latest weekly](reports/weekly/2026-W50.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
