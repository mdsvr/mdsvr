<p align="center">
  <img src="assets/voyage.svg" width="100%" alt="Sea chart of my route so far: VIT-AP University, SwiftSafe, FlyRank, AeroPatch, then microsoft/FreeHand as the #9 contributor">
</p>

<p align="center">
  <a href="https://mdsvr.github.io"><img src="https://img.shields.io/badge/Portfolio-mdsvr.github.io-0F2B46?style=for-the-badge&labelColor=0F2B46&color=1B4E57" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/durgasaivardhanreddymeka/"><img src="https://img.shields.io/badge/LinkedIn-durgasaivardhanreddymeka-0F2B46?style=for-the-badge&logo=linkedin&labelColor=0F2B46&color=1B4E57" alt="LinkedIn"></a>
  <a href="mailto:vardhanmdsvr@gmail.com"><img src="https://img.shields.io/badge/Email-vardhanmdsvr%40gmail.com-0F2B46?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0F2B46&color=1B4E57" alt="Email"></a>
</p>

I'm an AI/ML engineer from Vijayawada with a B.Tech in AI & ML from VIT-AP (2025). I've worked as an ML intern at FlyRank and a cybersecurity AI/ML researcher at SwiftSafe. Most of what I build is an agent that does real work, plus the guardrails that keep it from doing damage.

## Charted upstream

**#9 contributor to [microsoft/FreeHand](https://github.com/microsoft/FreeHand/graphs/contributors)** by commits over the last 3 months. Every fix below shipped with a regression test.

| PR | What it fixed |
|---|---|
| [**#856**](https://github.com/microsoft/FreeHand/pull/856) | Reopening a conversation while the model was still writing showed the reply from the middle. The server now returns the reply so far with the number of its last event, and the page resumes the stream after that number, so nothing is lost or repeated. Fixes [#841](https://github.com/microsoft/FreeHand/issues/841). |
| [**#852**](https://github.com/microsoft/FreeHand/pull/852) | With one conversation open in two tabs, saving a draft in one tab wiped the files and images attached in the other. Each tab now writes only the attachments it changed. Fixes [#844](https://github.com/microsoft/FreeHand/issues/844). |
| [**#563**](https://github.com/microsoft/FreeHand/pull/563) | Branch and remote names starting with `-` could inject Git options. They're now rejected, and `git push --set-upstream` separates arguments with `--`. Verified on macOS and Linux CI, Python 3.10–3.14. Fixes [#531](https://github.com/microsoft/FreeHand/issues/531). |

## Ships I've built

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mdsvr/AeroPatch">AeroPatch</a></h3>
      <sub>AI × AppSec</sub>
      <p>Finds and fixes Python vulnerabilities on a 4 GB laptop GPU with a 4B model. Opengrep and Bandit detect, a repair loop patches, and a network-less Docker sandbox verifies, with a frontier-model fallback and an MCP server. Hardened against forged verdicts, SSRF, symlink escapes and secret leaks.</p>
      <sub>Python · Docker · MCP · Qwen3.5-4B · Apache-2.0</sub>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mdsvr/Quintyx">Quintyx</a></h3>
      <sub>Multi-agent systems</sub>
      <p>Autonomous multi-agent trading framework. LLM calls fall back <code>Gemini → OpenRouter → OpenAI → offline</code>, signals come from a parallel indicator engine with Hurst regime detection, and a confidence-gated risk layer decides. Tested with a no-lookahead backtester and walk-forward tuning.</p>
      <sub>Python · FastAPI · WebSockets · LLMs</sub>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mdsvr/flyrank">FlyRank Search Ranking</a></h3>
      <sub>Applied ML</sub>
      <p>Ranking pipeline on ~79M production search rows across 28 clients. Nested CV over 16 configs picked an 8-feature logistic regression that beat the hand-written baseline at <code>precision@50</code>: <b>0.90 vs 0.68</b>, under client-clustered bootstrap resampling.</p>
      <sub>Python · Scikit-learn · Pandas</sub>
    </td>
  </tr>
</table>

## On board

<p>
  <a href="https://www.python.org" title="Python"><img src="https://skillicons.dev/icons?i=python&theme=dark" alt="Python" height="48"></a>
  <a href="https://www.typescriptlang.org" title="TypeScript"><img src="https://skillicons.dev/icons?i=ts&theme=dark" alt="TypeScript" height="48"></a>
  <a href="https://pytorch.org" title="PyTorch"><img src="https://skillicons.dev/icons?i=pytorch&theme=dark" alt="PyTorch" height="48"></a>
  <a href="https://scikit-learn.org" title="scikit-learn"><img src="https://skillicons.dev/icons?i=sklearn&theme=dark" alt="scikit-learn" height="48"></a>
  <a href="https://fastapi.tiangolo.com" title="FastAPI"><img src="https://skillicons.dev/icons?i=fastapi&theme=dark" alt="FastAPI" height="48"></a>
  <a href="https://www.docker.com" title="Docker"><img src="https://skillicons.dev/icons?i=docker&theme=dark" alt="Docker" height="48"></a>
  <a href="https://www.postgresql.org" title="PostgreSQL"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" alt="PostgreSQL" height="48"></a>
  <a href="https://www.mongodb.com" title="MongoDB"><img src="https://skillicons.dev/icons?i=mongodb&theme=dark" alt="MongoDB" height="48"></a>
  <a href="https://github.com/features/actions" title="GitHub Actions"><img src="https://skillicons.dev/icons?i=githubactions&theme=dark" alt="GitHub Actions" height="48"></a>
  <a href="https://www.kernel.org" title="Linux"><img src="https://skillicons.dev/icons?i=linux&theme=dark" alt="Linux" height="48"></a>
</p>

LLMs and RAG · multi-agent orchestration · hybrid retrieval (BGE + BM25) · NLI-checked citations · MCP · network-isolated sandboxing

## Log of the year

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mdsvr/mdsvr/output/github-contribution-grid-snake-dark.svg">
  <img alt="My GitHub contribution graph, eaten square by square" src="https://raw.githubusercontent.com/mdsvr/mdsvr/output/github-contribution-grid-snake.svg">
</picture>
