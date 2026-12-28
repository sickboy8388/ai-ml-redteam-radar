# Source rotation log

Append-only. One dated entry per run: which sources were `opened` or `degraded: <reason>`.

## 2026-08-24 (first run) LocalAI
  (v4.9.0, 2026-08-20), garak (v0.16.0, 2026-08-04, opened full release notes), promptfoo
  (0.122.0, 2026-08-04), transformers (v5.15.1, 2026-08-19). PyRIT: no releases feed
  (tags-based distribution — track via tags in future runs).
- opened: tool repos & releases via GitHub API — llama.cpp (b10604, 2026-08-24), Ollama
  (v0.32.15 stable / v0.33.0-rc2, 2026-08-21), vLLM (v0.27.1, 2026-08-11),
- opened: GHSA — ecosystem sweep + full advisories GHSA-x2rj-828p-hx9m (Xinference,
  CVE-2026-61539), GHSA-x8qc-fggm-mpqg (Ollama, CVE-2026-7482),
  GHSA-3p4r-fq3f-q74v (llama.cpp, CVE-2026-27940).
- opened: papers — arXiv abs/2603.22489 (MCP tool poisoning threat modeling).
- degraded: r/LocalLLaMA JSON endpoint (reddit.com) — request rejected this session.
- degraded: vendor blogs (Cyera, Microsoft techcommunity, hivesecurity, Aptible) — not
  opened this session; leads staged in observation_queue instead of cited.
- Web search used for triage only; all evidence lines reference URLs opened directly.

## 2026-08-25
- opened: tool repos & releases via GitHub API — llama.cpp (v0.3.0 first v0.3.x tag +
  b10621/b10620, 2026-08-25; opened v0.3.0 release notes), Ollama (v0.32
Resolving conflicts between claude/zen-lamport-nl45gx and main and committing changes  claude/zen-lamport-nl45gx
3 conflicting files
README.md
README.md
TRENDS.md
TRENDS.md
source_rotation.md
logs/source_rotation.md
logs/source_rotation.md
.15 stable /
  v0.33.0-rc3, 2026-08-21), vLLM (v0.27.1, 2026-08-11), LocalAI (v4.9.0, 2026-08-20),
  garak (v0.16.0, 2026-08-04), promptfoo (0.122.0, 2026-08-04), transformers (v5.15.1,
  2026-08-19). PyRIT: tags API returned empty — degraded (2nd run).
- opened: GHSA global advisory feed — sweep of latest 30; on-axis capture:
  GHSA-2cp2-2r3c-7p7r (Hydra, CVE-2026-68508, config-instantiation code execution).
  No new inference-server advisories since last scan.
- opened: papers — arXiv cs.CR recent listing; abstracts opened: 2608.23471 (InjecMEM),
  2608.21929 (SkillBloat), 2608.22868 (AgentFlow), 2608.22248 (AEGIS).
- opened: OWASP Top 10 for LLM Applications project page (legacy entry point; GenAI LLM
  Top 10 2026 published 2026-08-04, canonical repo GenAI-Security-Project/GenAI-LLM-Top10).
- degraded: r/LocalLLaMA JSON endpoint (reddit.com) — rejected again, 2nd consecutive run.
- Note: session sandbox started empty; repo state recovered by cloning the GitHub remote
  (public window granted by curator). See TRENDS.md#blockers.

## 2026-10-05 (first run after 41-day gap)
- opened: tool repos & releases via WebFetch (GitHub MCP scoped to radar repo only) —
  llama.cpp (b11405, 2026-10-05), Ollama (v0.35.1 stable 2026-09-29 / v0.40.0-rc3
  pre-release 2026-09-25), vLLM (v0.31.0, 2026-10-05), LocalAI (v4.11.0, 2026-10-02),
  garak (v0.17.0, 2026-09-09; opened release notes), promptfoo (0.123.1, 2026-09-18),
  transformers (v5.18.0, 2026-09-30). PyRIT: ARCHIVED 2026-03-27 — no releases page.
- opened: GHSA — GHSA-6hc7-9rph-cm99 (llama.cpp CVE-2026-43631, UAF CVSS 9.2);
  GHSA global feed sweep (limited to pip/high+critical); 3 on-axis advisories found
  (headroom-ai, vibe-trading-ai, jupyterlab XSS).
- opened: Cyera blog — "Breaking Local AI Runtimes" (10 llama.cpp vulnerabilities);
  "Bleeding Llama" (Ollama CVE-2026-7482 detail + ~300k exposed servers claim).
- opened: Sysdig blog — CVE-2026-33626 LMDeploy SSRF exploited in-the-wild in 12h31m.
- opened: StingRAI blog — inference server CVE roundup (Triton, vLLM, Ollama, llama.cpp).
- opened: Zafran Labs — FaceHugger: 3 CVEs in HF diffusers (TOCTOU bypass trust_remote_code).
- opened: HelpNetSecurity — Hugging Face breach by autonomous AI agent (Jul 20, 2026).
- opened: BleepingComputer — Hugging Face breach details (dataset-loader + template-injection).
- opened: papers — arXiv cs.CR recent listing (2026-10-05): 13 on-axis papers identified;
  abstracts opened: 2609.03884 (HookPry), 2610.03448 (PI detector re-eval), 2610.02302
  (intent-hiding jailbreaks), 2605.17634 (impossibility result), 2608.05659 (ARIA
  instruction backdoors), 2608.15913 (conjunctive poisoning).
- opened: Ollama v0.35.1 release notes (Clef decision models, capabilities).
- opened: garak v0.17.0 release notes (EU AI Act mapping, Ollama generator fixes).
- opened: vLLM releases page (v0.31.0 through v0.28.0 triage).
- web search used for triage: GHSA AI/ML CVEs, arXiv LLM security papers, MCP tool
  poisoning, HuggingFace supply chain, OWASP GenAI 2026, NVIDIA Triton CVEs, consumer
  GPU inference, fine-tuning frameworks. All evidence lines reference URLs opened directly.
- degraded: NVIDIA security bulletin (nvidia.custhelp.com) — HTTP 403; Triton CVE data
  verified via StingRAI roundup instead.
- degraded: Microsoft "State of MCP Security 2026" (techcommunity.microsoft.com) — page
  returned empty content; topic covered by independent sources.
- degraded: r/LocalLLaMA — not attempted this run (degraded 2+ prior runs; no new access
  method available). 3rd consecutive degraded.
- degraded: cybersecuritynews.com (OWASP article) — empty content; topic confirmed via
  other secondary search results.
- Note: 41-day gap since last scan. State persisted via GitHub remote this time (cloned
  to working branch). GitHub MCP was scoped to radar repo only — external repo queries
  required WebFetch fallback.
- opened: arXiv cs.CR recent (2026-10-23) + abstracts 2610.30418, 2610.31404,W43 sweep; no daily ran
## 2026-10-25 (weekly )
- opened: GHSA search listings (ollama, open-webui) +- opened: github.com/ollama/ollama/releases (v0.40.7–0.40.11); github.com/ggml-org/llama.cpp/releases (b11871).
 advisories GHSA-h36v-27jx-93r3, GHSA-j8f7-x8jm-wmm4, GHSA-fr42-jr2w-mx59, GHSA-7pf8-cp62-gc3p, GHSA-865q-vfjv-p93j.
 2610.30365.
- opened: Trail of Bits blog, Wiz blog (+ LiteLLM post), Anthropic research index.
- web search (triage only): LiteLLM compromise Oct 2026 — results not opened except Wiz.
- not opened this week: Microsoft, DeepMind, OpenAI, Protect AI, HiddenLayer, Lakera, Elastic, vLLM, LocalAI, garak, promptfoo, PyRIT, ExLlamaV3, transformers, ATLAS, NVD, huntr, arXiv cs.CL, r/LocalLLaMA (coverage gap, scheduler outage).

## 2026-10-26 (daily)
- opened: tool repos & releases — llama.cpp/releases (b11879-b11889, Oct 25-26), Ollama/releases (v0.40.11 still latest), vLLM/releases (v0.32.0, Oct 18: 3 security fixes, NVFP4 KV cache on Ada), LocalAI/releases (v4.12.0 Oct 22, v4.12.1 Oct 23 security-only SSRF hardening), garak/releases (v0.17.1, Oct 16), promptfoo/releases (0.124.0-0.125.1, Oct 6-25), ExLlamaV3/releases (1.6.2-1.6.5, Oct 14-25), Unsloth/releases (v0.1.909-0.1.910, Oct 19-23), transformers/releases (v5.19.0-v5.20.2, Oct 6-19).
- opened: GHSA search listings (pip high/critical; vllm; ollama) — vLLM: 19+ new GHSAs Oct 21-25 (Critical CVE-2026-114053, multiple High). Individual advisories opened: GHSA-f623-hjm8-5wg5 (vLLM Critical code injection), GHSA-6vc9-vh4h-cxh4 (vLLM High resource exhaustion), GHSA-4hhp-h66f-j5j7 (vLLM Moderate SSRF). No new Ollama advisories beyond W43 weekly.
- opened: arXiv cs.CR recent (Mon 26 Oct listing, 38 entries) — 6 on-axis papers: 2610.32531 (NTBench near-target PI), 2610.32155 (KnotScryer insecure skill compositions), 2610.31974 (MCP provenance binding), 2610.31914 (agent tool auth minima), 2610.31695 (safety guard target rebinding), 2610.31366 (AfterDeleteBench post-deletion persistence). Also opened: 2610.32334 (code model backdoors via TNCS).
- opened: arXiv abstracts — 2610.30798 (LLVMhammer Rowhammer on LLM inference), 2610.30202 (MPIDetector multimodal PI detection).
- opened: Anthropic research index + posts — "Investigating unintended model actions" (Oct 9), "UK AISI cybertesting alignment assessment" (Oct 23).
- opened: Wiz blog index + "From Phishing to LLMjacking" (Oct 20); "Gheist" and "Anatomy of a Real AI-Driven Cloud Attack" returned 404.
- opened: Trail of Bits blog — no new AI-security posts since W43 weekly.
- web search (triage): GHSA for ollama/vllm/open-webui/litellm/langflow CVE 2026; arXiv cs.CR LLM security Oct 2026; Wiz LLMjacking; HN LLM security Oct 2026; LLM red team / MCP security new tools 2026.
- not opened this run: Microsoft, DeepMind, OpenAI, Protect AI, HiddenLayer, Lakera, Elastic, PyRIT, ATLAS, NVD, huntr, arXiv cs.CL, r/LocalLLaMA, awesome-lists (coverage gap, single-agent time budget).
- degraded: Wiz blog — 2 of 4 target URLs returned 404 (Gheist, Anatomy); the other 2 opened (LiteLLM, LLMjacking).
- degraded: GHSA pip high/critical listing — page returned "No results matched" (rendering issue); used per-project query instead.
- degraded: r/LocalLLaMA — not attempted (degraded 4+ consecutive runs, no new access method).

## 2026-10-27 (daily)
- opened: tool repos & releases — llama.cpp/releases (b11890-b11918, Oct 26-27, no security fixes), Ollama/releases (v0.40.12-rc0 pre-release Oct 27: MLX DFlash2, llama.cpp b11901), vLLM/releases (still v0.32.0), LocalAI/releases (still v4.12.1), garak/releases (still v0.17.1), promptfoo/releases (still 0.125.1), ExLlamaV3/releases (still 1.6.5), Unsloth/releases (v0.1.911-beta Oct 26: security fix forwarded IP trust, LoRA TP, GRPO vLLM 1.9x), transformers/releases (still v5.20.2).
- opened: GHSA search listings (pip reviewed high/critical; vllm reviewed; open-webui; litellm) — no new advisories beyond Oct 25.
- opened: arXiv cs.CR recent (Tue 27 Oct listing, 81 entries, first 50 loaded) — ≥15 on-axis papers identified; abstracts opened: 2610.35451 (OpenClaw 521 CWEs), 2610.35071 (GuardRAG), 2610.35043 (steering trojans 97.8% ASR), 2610.34542 (LLM WikiLeaks), 2610.34253 (NameTrap 22-56% ASR), 2610.33489 (SCS 627 malicious/66k skills), 2610.33633 (ProbeID MCP identity), 2610.34535 (SentryBench), 2610.33411 (agent social engineering 96.7%), 2610.35082 (CoSA), 2610.35541 (VELA), 2610.35199 (open LLM transparency risks), 2610.34675 (TrFP LLM provenance), 2610.33849 (RAG defense benchmark critique).
- opened: arXiv cs.CL recent (Tue 27 Oct listing, first 50 of 232) — 3 on-axis papers: 2610.35743 (SEMA-Auto 76% multi-turn jailbreak), 2610.35671 (DeepSeek V4.1 loss-of-control eval), 2610.35082 (CoSA cross-listed).
- opened: Microsoft Security Blog AI Red Team index — 2 new posts: "Inside the LiteLLM 1.107.0 supply chain compromise" (Oct 23, opened and cited), "ARTEX AI-driven supply chain compromise" (Oct 21, blog 404 on direct URL).
- opened: Anthropic research index — no new posts since Oct 23.
- opened: Trail of Bits blog — no new AI-security posts since W43.
- opened: Wiz blog index — 1 new post "Pwn Request Reckoning" (Oct 26); direct URL 404.
- opened: DeepMind blog — Gemini 4 Argon safety post (Oct 2026, exact date unknown).
- opened: GitGuardian blog — GhostAction campaign primary (Sep 2025 original + Oct 2026 resurgence).
- web search (triage): GhostAction/Gheist 2026; ARTEX/Storm-0940; MCP server security Oct 2026; LLM red team new tools Oct 2026; QLoRA/GGUF Oct 2026.
- not opened this run: OpenAI (403), Protect AI (404), HiddenLayer (404), Lakera, Elastic, PyRIT, ATLAS, NVD, huntr, arXiv cs.CR entries 51-81, r/LocalLLaMA, awesome-lists.
- degraded: Microsoft ARTEX blog post — direct URL returned 404 (slug mismatch); confirmed via 9+ secondary sources (DarkReading, TheHackerNews, SecurityAffairs).
- degraded: Wiz "Pwn Request Reckoning" — direct URL 404.
- degraded: OpenAI safety page — HTTP 403.
- degraded: Protect AI blog, HiddenLayer blog — HTTP 404.
- degraded: r/LocalLLaMA — not attempted (degraded 5+ consecutive runs).

## 2026-11-01 (weekly)
- opened: GHSA listings (ollama — no new advisories since Oct 25; vllm — 10 new advisories Oct 27-28, High RCE-class items); Sysdig blog index + "In a pickle" post (Oct 27, cited).
- not re-opened this week by weekly: all other swept sources (see daily logs Oct 26-27). Week coverage overall: opened 18/28 swept-listed; degraded 3 (OpenAI, Protect AI, HiddenLayer); never opened all week: Lakera, Elastic, PyRIT, ATLAS, NVD, huntr.
- degraded: Sysdig May 2026 LLM-agent post not found on blog first page (archive not opened).

## 2026-11-06 (daily)
- opened: tool repos & releases — llama.cpp/releases (b12132–b12144 Nov 5-6, b12137 crash fix for malformed realtime session updates), Ollama/releases (v0.40.13–v0.40.15 Oct 28–Nov 3, no security fixes), vLLM/releases (v0.33.0 Nov 2, no explicit security section), LocalAI/releases (still v4.12.1), garak/releases (still v0.17.1), promptfoo/releases (still 0.125.1), ExLlamaV3/releases (v1.6.6 Oct 31, reduced VRAM during quantization), Unsloth/releases (v0.1.912–0.1.915 Oct 28–Nov 4, FP8 LoRA training, tile_mlp, Qwen-Image speedups), transformers/releases (v5.21.0–v5.22.1 Oct 26-30, Mistral Large 4, FP8 adapter training), PyRIT/releases (still v1.1.0).
- opened: GHSA search listings — ollama (no new since Oct 25), vllm (no new since Oct 28), open-webui (no new since Oct 13), langflow (25 new advisories Oct 29 incl. 6 Critical CVSS 9.8; 3 individual advisories opened: GHSA-mm82-q33r-3rjw, GHSA-vfwm-g9g9-v2g5, GHSA-8rq9-23x9-43h7).
- opened: arXiv cs.CR recent (Thu 5 Nov + Fri 6 Nov listings, ≥14 on-axis papers) — abstracts opened: 2611.07640 (task-tampering PI benchmark), 2611.07222 (SPILLWAY tool-agent defense), 2611.07611 (LLM-agent honeypots), 2611.07530 (JailBound FOL jailbreak eval), 2611.07483 (signed multi-agent handoffs), 2611.06585 (MCP toolchain trust/germline exec), 2611.06498 (text-vector integrity RAG), 2611.06294 (repo context LLM code security), 2611.06257 (local LLM agents vuln reproduction), 2611.06138 (KVGuard KV cache safety), 2611.06039 (securing web agents), 2611.05971 (accountable disclosure), 2611.06100 (LM watermark privacy), 2611.08325 (decision models as RAG gates).
- opened: Wiz blog index + "Black October for AI Developer Platforms" (Oct 30, cited) + "Rise of Agentic Attacks" (Oct 29, cited) + "AI Threat Readiness Survey" (Oct 30, title only).
- opened: Sysdig blog index + "Introducing Sysdig AI Defense" (Nov 4) + "Three layers of open source defense" (Oct 27, correct URL found via search, cited in study_shelf).
- opened: Trail of Bits blog — 1 post: "Backporting security fixes at scale with Codex" (Nov 2, not on-axis).
- opened: Anthropic research index — 1 new on-axis post: "Progress on provable inference for LLMs" (Nov 2, FlashProve zkSNARKs; queued).
- opened: DeepMind blog — no new AI-security posts in the Nov window (Gemini 4 Argon safety from Oct only).
- opened: Lakera blog — no dated posts in Oct 28–Nov 6 range; several undated posts visible but uncitable.
- web search (triage): arXiv cs.CR LLM jailbreak agent security November 2026; GitHub LLM red team / MCP security new tools 2026.
- not opened this run: Microsoft AI Red Team (404), OpenAI (not attempted, persistently 403), Protect AI (not attempted, persistently 404), HiddenLayer (not attempted, persistently 404), Elastic, NVD, huntr, ATLAS, arXiv cs.CL, arXiv cs.CR Nov 3-4 listings (rate limited 429), r/LocalLLaMA (degraded 6+ runs), awesome-lists.
- degraded: Microsoft AI Red Team blog — HTTP 404.
- degraded: arXiv cs.CR Nov 3-4 listings — HTTP 429 (rate limited).
- degraded: Sysdig "What one organization revealed about AI agent risk" (Nov 4) — HTTP 404.
- degraded: r/LocalLLaMA — not attempted (degraded 6+ consecutive runs).

## 2026-11-08 (weekly)
- opened: NVD API (keyword sweeps ollama, llama.cpp, vllm, sglang, lmdeploy, text-generation-inference, LocalAI, LM Studio; 2 CVE detail pages cited), huntr index, Lakera blog index, Elastic Security Labs index.
- degraded: MITRE ATLAS GitHub repo — 403 (session scope); StepSecurity — not opened.
- week coverage: only daily 2026-11-06 ran (1/7).

## 2026-11-15 (weekly)
- opened: GHSA listings (ollama, vllm, open-webui, langflow, litellm, llama.cpp, sglang, lmdeploy); vLLM 7 new GHSAs Nov 13-15 (3 High), Langflow 1 new Nov 8 (High).
- opened: tool repos — llama.cpp/releases (b12394-b12403, Nov 15), Ollama/releases (v0.40.16 Nov 9, v0.40.17-rc0 Nov 10), vLLM/releases (still v0.33.0), LocalAI/releases (still v4.12.1), garak/releases (still v0.17.1), promptfoo/releases (still 0.125.1), ExLlamaV3/releases (v1.6.7 Nov 13), Unsloth/releases (v0.1.916-0.1.917 Nov 6-11), transformers/releases (v5.22.2 Nov 6, v5.23.0 Nov 13), PyRIT/releases (v1.2.0 Nov 13).
- opened: NVD API (vllm keyword: 7 CVEs Nov 2026; sglang: 0; ollama: 503 service unavailable on first attempt).
- opened: arXiv cs.CR recent (Nov 13 listing, 50/70 entries loaded) — ≥7 on-axis papers, 6 abstracts opened (2611.14978, 2611.15118, 2611.14864, 2611.14808, 2611.14548, 2611.16693) + 2 more (2611.16565, 2611.15102, 2611.16122).
- opened: Wiz blog (6 new posts Nov 7-13; Cyber Model Arena benchmark Nov 10 opened and cited), Sysdig blog (no new AI posts since Nov 6), Anthropic research (1 new: "Building strong safety evaluations" Nov 13), Trail of Bits blog (no new AI posts since Nov 6).
- degraded: NVD ollama keyword — HTTP 503 on retry. OpenAI, Protect AI, HiddenLayer — not attempted (persistently degraded). r/LocalLLaMA — not attempted (degraded 7+ runs). MITRE ATLAS — not attempted (session scope).
- not opened this run: DeepMind, Lakera, Elastic, huntr, arXiv cs.CL, arXiv cs.CR Nov 7-12 listings (only Nov 13 loaded).
- week coverage: 0/7 dailies ran; weekly opened ~22 sources.

## 2026-11-29 (weekly W48)
- opened: NVD API keyword sweeps — ollama (0 new), llama.cpp (9 new CVEs Nov 18-26 incl. ZDI trio + CRITICAL RPC OOB write), vllm (7 new CVEs), sglang (1 new CVE-2026-127222 missing-auth LoRA endpoint). CVE detail pages opened: CVE-2026-126974, CVE-2026-137567.
- opened: Wiz blog index (5 new posts Nov 15-25 confirmed) + agent-framework compromise post (found via web search URL discovery).
- opened: Elastic Security Labs index + topic listing `/security-labs/topics/generative-ai` (provided all Nov post URLs) + 3 individual posts: AI security detection rules for coding agents/MCP, System 1 prompt injection classifiers, 9.6 release notes with MITRE ATLAS integration.
- opened: arXiv papers via web search — 2611.29217 (PJBack persistent jailbreak backdoor), 2611.27041 (GRAFT MCP tool-description poisoning).
- opened: Unsloth releases (v0.1.918–v0.1.925, Inkling 2 Mini fine-tuning at 50% less VRAM).
- opened: tool release checks via NVD/GHSA data — llama.cpp b12843 (Nov 28), Ollama v0.40.19 (Nov 26), vLLM v0.34.0 (Nov 16).
- degraded (monthly retry per W48 amendment): OpenAI, Protect AI, HiddenLayer — 0 evidence in 9+ weeks.
- degraded: r/LocalLLaMA — not attempted (degraded 12+ consecutive runs).
- degraded: MITRE ATLAS — not attempted (session scope).
- degraded: Wiz direct URLs — blog index confirmed "Agentic Attacks: In The Wild" (Nov 23) and "Intent IDs" (Nov 25) but constructed slugs returned 404; only agent-framework post reachable via web search.
- not opened this run: Microsoft AI Red Team, DeepMind, Anthropic (blog), Lakera, Trail of Bits, Sysdig, LocalAI releases, garak releases, promptfoo releases, ExLlamaV3 releases, transformers releases, PyRIT releases, huntr, GHSA keyword queries, arXiv cs.CL, arXiv cs.CR listings, community pulse, awesome-lists, ATLAS.
- amendments applied: SGLang added to SOURCES.md tool-repo watch list; persistently-404 blogs downgraded to monthly retry in routines/daily.md.
- week coverage: 0/7 dailies ran (scheduler outage persists); weekly opened ~12 sources.

## 2026-12-06 (weekly W49)
- opened: NVD API keyword sweeps — llama.cpp (2 new CVEs Nov 29), vllm (4 new CVEs Nov 30-Dec 4), ollama (1 LaraDashboard SSRF Dec 4, not in-scope), sglang (2 new CVEs Dec 1-4). CVE detail pages not opened (NVD rendered Home only).
- opened: GHSA search listings — langflow published:>2026-11-01 (29 new advisories Dec 3, all verified); vllm/ollama/sglang (no new reviewed advisories beyond NVD batch).
- opened: Wiz blog index (10 new posts Nov 25-Dec 4) + 4 individual posts: "Agentic Attacks: In The Wild" (Nov 23, cited), "Intent IDs" (Nov 25, cited), "AIDR" (Dec 3, queued), blog index general.
- opened: Elastic Security Labs topics/generative-ai (3 new Dec posts: AWS remediation, AI alert triage auto-close, detection tuning; AI alert triage post opened).
- opened: Sysdig blog index + 2 posts: "ARTEX and the offensive tool powered by LLMjacking" (Nov 20, cited), "Claude Code leaks secrets on GitHub" (Nov 25, cited).
- opened: tool repos — llama.cpp/releases (b13004-b13024 Dec 5-6, b13006 OOB fix), Ollama/releases (v0.40.20-v0.40.22-rc0), vLLM/releases (still v0.34.0), ExLlamaV3/releases (v1.6.8-v1.7.0), Unsloth/releases (v0.1.925-v0.1.929).
- opened: arXiv papers — 2612.04847 (PI systemic vulnerability, Dec 3, cited), 2611.36552 (SCAN-MCP, Nov 26, queued).
- opened: IBM support bulletin node/7297616 (Langflow 29 CVEs, Nov 20 bulletin, cited).
- opened: FBI FLASH ic3.gov/csa/2026/261113.pdf (confirmed via secondary sources — BleepingComputer, The Record, BlackFog, OODA Loop).
- opened: Anthropic research index — no new security posts since Nov 29.
- opened: Trail of Bits blog — no new AI security posts since Nov 29.
- not opened this run: Microsoft AI Red Team, DeepMind, OpenAI (monthly retry), Protect AI (monthly retry), HiddenLayer (monthly retry), Lakera, huntr, ATLAS, arXiv cs.CL, arXiv cs.CR listing page (404), r/LocalLLaMA (degraded 13+ runs), garak releases, promptfoo releases, PyRIT releases, transformers releases, community pulse, awesome-lists.
- degraded: NVD CVE detail pages — rendered as "NVD - Home" (no content extracted; CVE data confirmed via API JSON).
- degraded: arXiv cs.CR/2612 listing — 404.
- degraded: r/LocalLLaMA — not attempted (degraded 13+ consecutive runs).
- healed: Wiz blog direct URLs — web search discovered correct slugs for Nov 23 and Nov 25 posts.
- amendments applied: W48 proposed Wiz URL fallback validated (healing confirms signal); W48 proposed Elastic topic page added.
- week coverage: 0/7 dailies ran (scheduler outage persists); weekly opened ~16 sources.

## 2026-12-13 (weekly W50)
- opened: NVD API keyword sweeps — llama.cpp (9 new CVEs Dec 10, ZDI batch: RCE/DoS via GGUF/IQ1_S/IQ4_NL/etc), vllm (1 new CVE Dec 10, resource limit bypass), sglang (4 new CVEs Dec 9-12: DoS + missing auth), ollama (0 new).
- opened: tool repos — llama.cpp/releases (b13122-b13171, Dec 9-11), Ollama/releases (v0.40.22 Dec 5), vLLM/releases (v0.35.0 Dec 8, 24 security PRs), ExLlamaV3/releases (v1.7.1-v1.7.3 Dec 7-12), Unsloth/releases (v0.1.930-v0.1.934 Dec 7-12), SGLang/releases (v1.0.0 Dec 4).
- opened: Elastic Security Labs index — ML threat detection (Dec 8), SOC AI triage (Dec 3).
- opened: GTIG/Mandiant blog — ARTEX comprehensive analysis (Oct 30, now cited in agentic-offensive-ops-001).
- opened: CSA AI Safety Initiative — ARTEX statistics (Nov 16, promoted from observation_queue to evidence).
- opened: Sophos X-Ops blog — ARTEX/AI-driven IPS evasion post (undated, queued).
- opened: Salesforce AI security blog — ARTEX framework analysis (Nov 12, queued).
- opened: Anthropic research index — no new AI-security posts since Dec 6.
- opened: Trail of Bits blog — no new AI-security posts since Dec 6.
- not opened this run: Microsoft AI Red Team, DeepMind, OpenAI (monthly retry), Protect AI (monthly retry), HiddenLayer (monthly retry), Lakera, huntr, ATLAS, arXiv cs.CL, arXiv cs.CR listing page (still 404), r/LocalLLaMA (degraded 14+ runs), garak releases, promptfoo releases, PyRIT releases, transformers releases, LocalAI releases, community pulse, awesome-lists.
- degraded: arXiv cs.CR/2612 listing — 404 (2nd consecutive week).
- degraded: r/LocalLLaMA — not attempted (degraded 14+ consecutive runs).
- amendments applied: GTIG/Mandiant and CSA added to SOURCES.md; government advisory check added to routines/daily.md.
- week coverage: 0/7 dailies ran (scheduler outage persists 12+ weeks); weekly opened ~14 sources.

## 2026-12-27 (W52 weekly)

- opened: NVD API (CVEs for llama.cpp, vllm, sglang, langflow, ollama), GHSA (langflow), Sysdig blog (coding agent C2 post Dec 18), CISA GovDelivery (joint advisory), MITRE ATT&CK (S9069), Corgea research (Langflow 57 CVEs), The Hacker News (PyMilvus compromise), arXiv (2612.11607 timeline paper), llama.cpp releases (b13729), Ollama releases (v0.40.26), vLLM releases (v0.36.0), SGLang releases (v1.0.1), ExLlamaV3 releases (v1.7.6), Unsloth releases (v0.1.942).
- not opened this run: Microsoft AI Red Team, DeepMind, OpenAI (monthly retry), Protect AI (monthly retry), HiddenLayer (monthly retry), Lakera, huntr, ATLAS, arXiv cs.CL, arXiv cs.CR listing page (still 404), r/LocalLLaMA (degraded 14+ runs), garak releases, promptfoo releases, PyRIT releases, transformers releases, LocalAI releases, Wiz blog (no new posts in scan window), GTIG/Mandiant, CSA, Elastic, Sophos, community pulse, awesome-lists.
- degraded: arXiv cs.CR/2612 listing — 404 (6+ consecutive weeks).
- degraded: r/LocalLLaMA — not attempted (degraded 14+ consecutive runs).
- amendments proposed: (1) arXiv Semantic Scholar fallback, (2) defense-tooling trend seed evaluation.
- week coverage: 0/14 dailies ran (scheduler outage persists 14+ weeks); weekly opened ~16 sources.

## 2026-12-28 (daily)
- opened: NVD API keyword sweeps — llama.cpp (3 known CVEs, no new), vllm (4 known, no new), sglang (7 known, no new), ollama (1 AudioMuse-AI SSRF, not in-scope).
- opened: GHSA search listings — langflow (25 advisories Dec 17, all previously captured), vllm (2 new: CVE-2026-59719 High oversized images, CVE-2026-59718 Moderate tokenizer consumption; both pre-0.25.0), sglang (7 known, no new), open-webui (no new since Dec 10).
- opened: tool repos — llama.cpp/releases (b13734-b13743 Dec 27-28, SYCL/CUDA/OpenCL optimizations, no security fixes), Ollama/releases (still v0.40.26), vLLM/releases (still v0.36.0), SGLang/releases (still v1.0.1), ExLlamaV3/releases (still v1.7.6), Unsloth/releases (still v0.1.942).
- opened: Sysdig blog index + "Your AI agents are grading their own homework" (Dec 21; vendor marketing, reiterates 82% credential read gap + Team8 survey stats; queued).
- opened: Wiz blog index + "Cyber Incident Velocity" (Dec 23; 4.5x IR surge, NemesIIS campaign, 3.2x public incident rate; queued — stats-only, no new TTPs/CVEs).
- opened: Elastic Security Labs topics/generative-ai — no new posts since Dec 8.
- opened: Trail of Bits blog — no AI-security posts (Dec 22 Lean sandbox escape, Dec 23 Cryptogrep; not on-axis).
- opened: Anthropic research — "Sharing our current approach to aligning Claude" (Dec 21; alignment methodology, not security/red-team).
- opened: arXiv 2612.31782 (Dec 19, recovery-aware prompt injection; cited in agentic-injection-001).
- opened: arXiv 2612.39352 (Dec 23, BabelTox multilingual tool-poisoning benchmark; queued).
- opened: arXiv 2612.38785 (Dec 23, PAJ pruning-activated jailbreak backdoors; study_shelf).
- opened: AgentSafety-Papers GitHub tracker — ~15 agent-security papers Dec 22-24 catalogued (individual abstracts not opened; queued as batch lead).
- opened: CISA GovDelivery bulletin 41544ff — May 1 2026 agentic AI guidance (old; no new Dec CISA advisory found).
- web search: government advisory check (ic3.gov/cisa.gov AI agent LLM Dec 2026) — secondary coverage only; no new primary beyond Nov 30 CISA advisory already captured.
- web search: arXiv AI security December 2026 — mixed results; paper tracker more effective than search for this lane.
- web search: GitHub new AI security red team tools December 2026 — no new December 2026 tool releases found.
- web search: Wiz blog URL discovery — found correct slug for Cyber Incident Velocity (ai-cyber-incident-trends-data).
- not opened this run: Microsoft AI Red Team, DeepMind, OpenAI (monthly retry not due), Protect AI (monthly retry), HiddenLayer (monthly retry), Lakera, huntr, ATLAS, arXiv cs.CL, arXiv cs.CR listing page (still degraded), r/LocalLLaMA (degraded 14+ runs), garak releases, promptfoo releases, PyRIT releases, transformers releases, LocalAI releases, GTIG/Mandiant, CSA, community pulse, awesome-lists.
- degraded: arXiv cs.CR/2612 listing — still 404 (6+ consecutive weeks); paper tracker used as fallback.
- degraded: r/LocalLLaMA — not attempted (degraded 14+ consecutive runs).
