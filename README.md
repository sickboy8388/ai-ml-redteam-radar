# AI-ML-RedTeam Radar

![trends](https://img.shields.io/badge/trends-5-3266ad?style=flat-square)
![accelerating](https://img.shields.io/badge/accelerating-3-e8590c?style=flat-square)
![watchlist](https://img.shields.io/badge/watchlist-19-6c757d?style=flat-square)
![updated](https://img.shields.io/badge/updated-2026--12--02-2f9e44?style=flat-square)

Autonomous tracker of the AI/ML security frontier — local & self-hosted model stacks, LLM
red teaming, AI supply-chain security, AI-assisted offense/defense, and AI security
standards — curated for a red team operator working with local models. Derived from
[TRENDS.md](TRENDS.md); regenerated on every scan.

## Since last scan (2026-12-02, daily)

- **local-inference-001** (accelerating, held): 5 new llama.cpp CVEs since W48 weekly — CVE-2026-133710 hrm_text RCE-class (CVSS4 8.5), CVE-2026-137057 GBNF grammar remote DoS (CVSS4 8.7), plus 3 more. 1 new vLLM + 1 new SGLang CVE. llama.cpp b12921 (Dec 2).
- **agentic-injection-001** (accelerating, held): arXiv Dec 1-2 carries ≥7 on-axis papers — Refusal Steering makes open-weight agents complete harmful tasks at 73%, SPAR RAG poisoning defeats defenses, PAMA evades vuln-detection agents at 61%. Paper velocity extreme (≥7/day).
- **agentic-offensive-ops-001** (emerging, held): Wiz "In The Wild" (Nov 23) and "Intent IDs" (Nov 25) posts NOW OPENED — ARTEX-Harvester campaign across dozen+ orgs, >1,400 exposed consoles, CyberStrikeAI AWS case study, detection technique via intent counters.
- **llm-frontend-001** (emerging, held): DORMANCY AVERTED — NVD sweep found 3 new CVEs in Ollama-integrated front-ends (one-hub SSRF, FlowIntel tool-use abuse, LaraDashboard SSRF).
- **ai-supplychain-001** (accelerating, held): no new evidence (15 days). transformers v5.25.0 enables Hub kernels by default — supply-chain surface widening queued.
- **Queue**: 19 live (2 promoted to evidence, 4 new items added).

## Trends

seed 0 · emerging 2 · accelerating 3 · mainstreaming 0 · dormant 0

| Trend | Stage | Latest signal |
|---|---|---|
| [Self-hosted inference server attack surface (GGUF parsing, server UAFs, unauth APIs)](TRENDS.md#trends) | accelerating | [2026-11-26](https://nvd.nist.gov/vuln/detail/CVE-2026-137567) — llama.cpp RPC server OOB write (CVSS4 9.3 CRITICAL): unauthenticated heap write via zero-element tensors; +5 new llama.cpp CVEs this scan |
| [Agentic prompt-injection & agent-subsystem attacks (tools, skills, memory, hooks)](TRENDS.md#trends) | accelerating | [2026-12-01](https://arxiv.org/abs/2612.01145) — Refusal Steering (EACL 2027): open-weight agents drop refusal to 0–3%, complete harmful tasks at 73% |
| [AI model & pipeline supply-chain attacks (model hubs, diffusers, deployment artifacts)](TRENDS.md#trends) | accelerating | [2026-11-17](https://www.wiz.io/blog/malicious-version-of-microsofts-agent-framework-published-to-pypi) — Microsoft agent-framework PyPI compromise: .pth credential stealer; 2nd AI package attack after litellm |
| [Self-hosted LLM front-end, gateway & RAG-UI app-layer advisories](TRENDS.md#trends) | emerging | [2026-11-20](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-133875) — one-hub SSRF via Ollama provider; dormancy averted |
| [Autonomous AI-agent offensive operations & LLMjacking campaigns (ARTEX, CyberStrikeAI)](TRENDS.md#trends) | emerging | [2026-11-25](https://www.wiz.io/blog/agentic-offensive-frameworks-intent-ids-artex-cairn) — Wiz Intent IDs: ARTEX/Cairn detection via incrementing counters in victim logs |

## Tools & releases

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — b12921 (2026-12-02); security: 5 new CVEs (CVE-2026-133710 RCE CVSS 8.5, CVE-2026-137057 remote DoS CVSS 8.7, CVE-2026-134540 remote, plus 2 local); b12910 adds NUL-byte GGUF key validation; security floor: ≥b12659
- **[Ollama](https://github.com/ollama/ollama)** — v0.40.20-rc1 (2026-11-28, llama-server bump); security floor: ≥0.35.0 (CVE-2026-103663 path traversal)
- **[vLLM](https://github.com/vllm-project/vllm)** — v0.34.0 (2026-11-16, extensible KV cache default); CVE-2026-139818 multimodal uuid (Moderate, Nov 30); security floor: ≥0.31.0
- **[SGLang](https://github.com/sgl-project/sglang)** — CVE-2026-140260 NGRAMWorker (Low, Dec 1); CVE-2026-127222 missing-auth LoRA endpoint (Nov 18)
- **[LocalAI](https://github.com/mudler/LocalAI)** — v5.1.1 (2026-11-30); v5.0.0 major: desktop app, shared KV cache, Colibri MoE backend
- **[garak](https://github.com/NVIDIA/garak)** — v0.17.1 (2026-10-16)
- **[promptfoo](https://github.com/promptfoo/promptfoo)** — 0.126.0 (2026-11-18); stricter derived metrics, credential redaction
- **[transformers](https://github.com/huggingface/transformers)** — v5.25.0 (2026-12-01, Hub kernels enabled by default — supply-chain note; Kolibri 1.1 NVFP4 KV quantization)
- **[PyRIT](https://github.com/microsoft/PyRIT)** — v1.2.0 (2026-11-13); major: CoPyRIT GUI, GOAT/A2A/HackAPrompt targets, ASSERT scoring
- **[ExLlamaV3](https://github.com/turboderp-org/exllamav3)** — v1.6.8 (2026-12-01): improved CPU offloading, separate draft/target offloading configs; RTX 4070 Ti relevant
- **[Unsloth](https://unsloth.ai)** — v0.1.926-beta (2026-11-30): MoE offloading 2x for <16GB GPUs; v0.1.925: Inkling 2 Mini fine-tuning at 50% less VRAM; RTX 4070 Ti relevant

## Worth studying

- [Refusal Steering Creates Capable and Dangerous Agents](https://arxiv.org/abs/2612.01145) — arXiv (2026-12-01): refusal direction steering on 4 open-weight families drops refusal to 0–3% on AgentHarm; steered GPT-OSS-120B completes harmful tasks at 73%. Directly relevant for red-teaming with local open-weight models.
- [WITNESS: Execution Evidence for Tool Use](https://arxiv.org/abs/2612.01175) — arXiv (2026-12-01): 11 description-based defenses each left ≥33% harm; replica-gated commitment left no harm while keeping task completion unchanged. Practical defense blueprint.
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
[Ledger](TRENDS.md) · [Observation queue](TRENDS.md#observation_queue) · [Reports](reports/) · [Latest daily](reports/2026-12-02.md) · [Latest weekly](reports/weekly/2026-W48.md) · [Weekly reports](reports/weekly/) · [Source rotation log](logs/source_rotation.md) · [Calibration](logs/calibration.md)
