# Durga Sai Vardhan Reddy Meka (`mdsvr`)

**AI/ML & Security Engineer** · B.Tech AI & ML, VIT-AP (2025) · Ex-ML Intern @ FlyRank AI · Ex-Cybersecurity AI/ML Researcher @ SwiftSafe

Building production-grade ML pipelines, multi-agent systems, and security-hardened developer tools.

[![Portfolio](https://img.shields.io/badge/Portfolio-mdsvr.github.io-111827?style=flat-square)](https://mdsvr.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-durgasaivardhanreddymeka-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/durgasaivardhanreddymeka/)
[![Email](https://img.shields.io/badge/Email-mdsvrvardhan%40gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:mdsvrvardhan@gmail.com)

---

## Open Source Contributions

**#9 contributor to [microsoft/FreeHand](https://github.com/microsoft/FreeHand/graphs/contributors)** (by commits, last 3 months)

### Merged
- **[microsoft/FreeHand#856](https://github.com/microsoft/FreeHand/pull/856)** *(fixes [#841](https://github.com/microsoft/FreeHand/issues/841))* — Reopening a conversation while the model is still writing now shows the reply from its start. The server returns the reply so far with the number of its last event, and the page resumes the event stream after that number, so no text is lost or repeated between loading the conversation and connecting. Added server and browser regression tests.
- **[microsoft/FreeHand#852](https://github.com/microsoft/FreeHand/pull/852)** *(fixes [#844](https://github.com/microsoft/FreeHand/issues/844))* — With one conversation open in two tabs, saving a draft in one tab no longer wipes the files and images attached in the other. Each tab now writes only the attachments it changed, with a two-tab browser regression test.
- **[microsoft/FreeHand#563](https://github.com/microsoft/FreeHand/pull/563)** *(fixes [#531](https://github.com/microsoft/FreeHand/issues/531), commit `2b4cef1`)* — Fixed a Git CLI command-line option-injection vulnerability by rejecting leading-dash branch and remote names in `gitflow` and `workbench` push flows, enforcing `--` argument separation in `git push --set-upstream`, and adding cross-platform regression tests (verified across macOS & Linux CI, Python 3.10–3.14).
- **[mks257/CulRag#26](https://github.com/mks257/CulRag/pull/26)** — Removed leftover `PLACEHOLDER` markers across manuscript sections in the CulRAG nutrition RAG project.

### Active Upstream PRs
- **[microsoft/FreeHand#623](https://github.com/microsoft/FreeHand/pull/623)** — Keeps offline transcript edits provisional when a session resumes.
- **[microsoft/FreeHand#564](https://github.com/microsoft/FreeHand/pull/564)** *(fixes [#508](https://github.com/microsoft/FreeHand/issues/508))* — Added a `crypto.getRandomValues` UUID v4 fallback in the Web UI when `crypto.randomUUID` is unavailable on plain HTTP origins.
- **[microsoft/FreeHand#562](https://github.com/microsoft/FreeHand/pull/562)** *(fixes [#535](https://github.com/microsoft/FreeHand/issues/535))* — Fixed streamed OpenAI-compatible Chat Completions tool-call assembly for omitted, `null`, or reused `index` fields and `call_N` ID collisions.
- **[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall/pulls?q=is%3Apr+author%3Amdsvr)** *(7 open PRs)* — Windows automation safety guards, non-blocking file I/O in async server code, `--owner-token-stdin` to keep tokens out of the environment, and explicit UTF-8 text I/O.
- **[nasscomAI/onboarding-agent#9](https://github.com/nasscomAI/onboarding-agent/pull/9)** — Hardened agent execution with PII-redacted logs, fail-safe human escalation, retry/backoff, and `--max-steps` bounds.

---

## Strongest Projects

| Project | Focus | Highlights | Stack |
|---|---|---|---|
| **[AeroPatch](https://github.com/mdsvr/AeroPatch)** | AI × AppSec | Local-first Python vulnerability remediation on a 4 GB laptop GPU (4B model) with Opengrep/Bandit detection, repair loop, network-less Docker sandbox verification, frontier fallback, and MCP server (`Apache-2.0`). Hardened against forged verdicts, SSRF, symlink escapes and secret leaks. | Python, Docker, MCP, Qwen3.5-4B |
| **[Quintyx](https://github.com/mdsvr/Quintyx)** | Multi-Agent Systems | Autonomous multi-agent trading framework with multi-provider LLM fallback routing (`Gemini → OpenRouter → OpenAI → offline`), parallel indicator engine, Hurst regime detection, confidence-gated risk layer, no-lookahead backtester with walk-forward tuning, and FastAPI/WebSocket dashboard. | Python, FastAPI, WebSockets, LLMs |
| **[AEGIS-PAY](https://github.com/mdsvr/AEGIS-PAY)** | Fraud & Red-Teaming | Red-team/blue-team system for GenAI-enabled payment fraud: 53-vector attack atlas, synthetic payment simulator with fidelity checks, calibrated stacked ensemble with reason codes, and adaptive red-agent arena. | Python, ML Ensembles, GenAI Security |
| **[Veritas](https://github.com/mdsvr/veritas)** | Verified RAG | Research agent using hybrid retrieval (`BGE + BM25`, RRF), cross-encoder reranking, claim-level citations checked via NLI entailment (`MiniCheck`), and calibrated abstention — cutting false answers from 58% to 17% on a held-out set. | Python, BGE, BM25, MiniCheck NLI |
| **[FlyRank Search Ranking](https://github.com/mdsvr/flyrank)** | Applied ML | Search-ranking pipeline on ~79M production search rows across 28 clients; nested CV (16 configs) selected an 8-feature logistic regression beating the hand-rule baseline at `precision@50` (`0.90` vs `0.68`) under client-clustered bootstrap resampling. | Python, Scikit-learn, Pandas |
| **[TokenFold Bench](https://github.com/mdsvr/tokenfold-bench)** | LLM Context Infra | Benchmarks naive vs. retrieval vs. tiered symbol-skeleton folding on real repositories (`django/django` 400 files: 408,333 → 40,000 tokens while keeping full repo symbol awareness). | TypeScript, AST/Symbol Indexing |

---

## Tech Stack
- **Languages:** Python · TypeScript · SQL
- **AI / ML:** PyTorch · LLMs & RAG · Multi-Agent Orchestration · Hybrid Retrieval (BGE / BM25) · NLI Verification · Scikit-learn
- **Backend & Security:** FastAPI · Docker · Network-Isolated Sandboxing · PostgreSQL · MongoDB · MCP · GitHub Actions CI
