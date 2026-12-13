# Sources registry — AI-ML-RedTeam Radar

Agent-owned. The radar grows and prunes these lists itself (see routines). Mark verified
entries `[verified YYYY-MM-DD]`. This is a SEED list — replace/extend with your own.

## Primary feeds — swept every run (citable evidence)

Research / vendor security & AI-safety blogs (open the blog index, read new posts):
- Microsoft Security Blog (AI Red Team) — https://www.microsoft.com/en-us/security/blog/topic/ai-red-team/ (mirror: none verified yet)
- Google DeepMind — security & safety posts — https://deepmind.google/discover/blog/ (mirror: none verified yet)
- Anthropic — research & security posts — https://www.anthropic.com/research [verified 2026-10-25] (index opens)
- OpenAI — safety/security posts — https://openai.com/safety/ (mirror: none verified yet)
- Protect AI / huntr — https://protectai.com/blog and https://huntr.com/ (mirror: none verified yet)
- HiddenLayer blog — https://hiddenlayer.com/blog/ (mirror: none verified yet)
- Lakera blog — https://www.lakera.ai/blog [index opens 2026-11-08] (mostly undated posts; low yield)
- Trail of Bits blog — https://blog.trailofbits.com/ [verified 2026-10-25] (index opens)
- Wiz blog (AI/cloud security research) — https://www.wiz.io/blog [verified 2026-10-25] (index opens; Wiz produced the LiteLLM-compromise evidence)
- Sysdig Threat Research blog — https://www.sysdig.com/blog [verified 2026-12-13] (must-open evidence producer; LMDeploy exploitation, ML-pickle-defense-bypass, ARTEX/VAPT, Claude Code secrets leak; cited 4 consecutive weeks W46-W49)
- Google Threat Intelligence Group (GTIG) / Mandiant — https://cloud.google.com/blog/topics/threat-intelligence/ [verified 2026-12-13] (produced comprehensive ARTEX/agentic-offensive analysis; UNC7228 tracking)
- Cloud Security Alliance AI Safety Initiative — https://labs.cloudsecurityalliance.org/research/ [verified 2026-12-13] (ARTEX statistics, framework analysis)
- Elastic Security Labs (AI-assisted threats) — https://www.elastic.co/security-labs [verified 2026-11-29] (produced 143 AI detection rules, prompt injection classifiers, MITRE ATLAS integration in 9.6 release Nov 23). Also: topic page https://www.elastic.co/security-labs/topics/generative-ai [added W49] provides direct links to all AI-related posts.

Tool repos & releases (check `<repo>/releases`):
- llama.cpp — https://github.com/ggml-org/llama.cpp
- Ollama — https://github.com/ollama/ollama
- vLLM — https://github.com/vllm-project/vllm
- LocalAI — https://github.com/mudler/LocalAI
- NVIDIA garak (LLM vuln scanner) — https://github.com/NVIDIA/garak
- Microsoft PyRIT — https://github.com/microsoft/PyRIT [verified 2026-10-11] (Azure/PyRIT archived 2026-03-27; moved)
- promptfoo — https://github.com/promptfoo/promptfoo
- ExLlamaV3 — https://github.com/turboderp-org/exllamav3 [verified 2026-10-11]
- Unsloth — https://github.com/unslothai/unsloth/releases [verified 2026-10-18] (axis 1b; releases every 1–3 days)
- Hugging Face transformers — https://github.com/huggingface/transformers
- SGLang — https://github.com/sgl-project/sglang [verified 2026-11-29] (45+ GHSAs incl. 2 Critical; CVE-2026-127222 missing-auth LoRA endpoint found Nov 18)
- MITRE ATLAS — https://github.com/mitre-atlas/atlas-navigator-data

## CVE / advisory watch — swept every run
- NVD recent — https://services.nvd.nist.gov/rest/json/cves/2.0 [verified 2026-11-08] (curl works; use `keywordSearch=<ollama|llama.cpp|vllm|lmdeploy|"LM Studio">` with `pubStartDate/pubEndDate`; sleep ~6s between calls; produced LMDeploy/LM Studio/ggml-rpc evidence)
- GitHub Security Advisories — https://github.com/advisories
- huntr.com (AI/ML bug bounty & advisories) — https://huntr.com/ [index opens 2026-11-08; no citable dated items extracted yet]
- GHSA keyword queries for the app layer (`?query=open-webui`, `ollama`, `langflow`, `litellm`, `portkey`) [verified 2026-10-25] — produced the llm-frontend-001 cluster
- Vendor PSIRTs as they become relevant (NVIDIA, Hugging Face, Microsoft, Ollama)

## Papers — swept every run
- arXiv cs.CR recent — https://arxiv.org/list/cs.CR/recent (filter for LLM/ML-security terms)
- arXiv cs.CL recent — https://arxiv.org/list/cs.CL/recent (filter for jailbreak / safety / agent terms)

## Discovery topics — rotate ≥2 per run (GitHub / registry SEARCH, not watch)
- "llm jailbreak" ; "prompt injection" tool ; "llm red team"
- local llm security ; ollama exploit ; vllm vulnerability
- mcp server security ; agentic ai attack ; tool-use injection
- malicious huggingface model ; pickle deserialization ml
- awesome-llm-security / awesome-ai-security lists
- 12gb vram llm ; 4070 local llm ; consumer gpu inference
- qlora fine-tune 8b ; gguf quantization release ; speculative decoding llama.cpp
- local ai agent framework ; local rag stack

## Community pulse — intake only (never evidence, never name individuals)
- r/LocalLLaMA ; r/netsec (top/new)
- Hacker News (front page on-axis check)
- Curated newsletters / conference schedules (DEF CON AI Village, Black Hat, USENIX Security)

## Discovered-source candidates
<!-- auto-staged tally: domain — times seen — last artifact+date — first-seen date -->
- 2026-11-01 weekly: Lakera, Elastic, PyRIT, ATLAS, NVD, huntr unopened all week — heal-or-remove proposed (see weekly W44).
- 2026-11-08 weekly: NVD/huntr/Lakera/Elastic healed (all open via curl); ATLAS repo blocked in this sandbox (GitHub scope) — try atlas.mitre.org instead. No staged candidates met the promotion bar.
