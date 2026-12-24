<h1 align="center">Anthony Rodrigues</h1>

<p align="center">
  AI engineer at <a href="https://github.com/Keeper-Dating">Keeper</a>. I build agent-eval systems:
  <br>
  failure prediction, hallucination detection, RAG benchmarking.
</p>

<p align="center">
  <a href="https://drive.google.com/file/d/1CnuvI24nshxBWhTnqja6magfDju10BVu/view?usp=sharing"><img alt="Resume" src="https://img.shields.io/badge/Resume-0969da?style=flat-square&logo=googledrive&logoColor=white"></a>
  <a href="https://linkedin.com/in/anthonyrodrigues443"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0969da?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://anthonyrodrigues443.github.io/portfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-24292f?style=flat-square&logo=githubpages&logoColor=white"></a>
  <a href="mailto:anthonyrodrigues443@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-24292f?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

## Flagship work

<table>
<tr>
<td width="50%" valign="top">

### [AI-Agent-Failure-Predictor](https://github.com/anthonyrodrigues443/AI-Agent-Failure-Predictor)

[![CI](https://img.shields.io/github/actions/workflow/status/anthonyrodrigues443/AI-Agent-Failure-Predictor/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/anthonyrodrigues443/AI-Agent-Failure-Predictor/actions/workflows/ci.yml)

Every agent-observability dashboard alerts on context usage. I built a causal simulator of 20k agent runs to test that rule: **the context>80% alert misses 84% of agent failures**. The shipped model, a 1 MB calibrated CatBoost, out-ranks zero-shot Claude Opus on the same runs (**AUPRC 0.833 vs 0.738**) at roughly 32 µs per prediction.

<sub>CatBoost · 20k simulated runs · 47 tests</sub>

</td>
<td width="50%" valign="top">

### [AI-Agent-Conversation-Quality-Scorer](https://github.com/anthonyrodrigues443/AI-Agent-Conversation-Quality-Scorer)

[![CI](https://img.shields.io/github/actions/workflow/status/anthonyrodrigues443/AI-Agent-Conversation-Quality-Scorer/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/anthonyrodrigues443/AI-Agent-Conversation-Quality-Scorer/actions/workflows/ci.yml)

Hallucination detection on HaluEval-QA. **A 13-feature CPU tree beats zero-shot Claude Opus 4.8, Claude Haiku 4.5 and Codex GPT-5.5** at catching ungrounded answers (**0.9808 length-matched macro-F1**, about $0.0001 per 1k messages). The twist: ablation shows it is a 1-feature model in disguise, and the one slice it cannot catch is exactly where frontier models win.

<sub>HaluEval-QA · 13 features · ported to src/, reproduces the recorded numbers · 48 tests</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [RAG-Pipeline-Optimizer](https://github.com/anthonyrodrigues443/RAG-Pipeline-Optimizer)

[![CI](https://img.shields.io/github/actions/workflow/status/anthonyrodrigues443/RAG-Pipeline-Optimizer/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/anthonyrodrigues443/RAG-Pipeline-Optimizer/actions/workflows/ci.yml)

Measured each standard RAG lever on BEIR corpora with a harness validated against published BM25 numbers. **All four cross-encoder rerankers tested made retrieval worse** on a strong dense first stage. The final pipeline **ties the gold-context oracle on answer correctness (0.604)** with no reranker at all.

<sub>BEIR · validated against published BM25 · 45 tests</sub>

</td>
<td width="50%" valign="top">

### [iterate AI](https://github.com/anthonyrodrigues443/Autonomous-ML-And-LLM-Iteration-Agent)

[![CI](https://img.shields.io/github/actions/workflow/status/anthonyrodrigues443/Autonomous-ML-And-LLM-Iteration-Agent/ci.yml?branch=main&style=flat-square&label=CI&labelColor=24292f)](https://github.com/anthonyrodrigues443/Autonomous-ML-And-LLM-Iteration-Agent/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/iterate-ai?style=flat-square&label=pypi&labelColor=24292f&color=0969da)](https://pypi.org/project/iterate-ai/)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/iterate-ai?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=downloads)](https://pepy.tech/projects/iterate-ai)

An autonomous agent that proposes, runs, scores and remembers ML experiments, so shipped models and prompts don't rot. Runs the full propose-run-score-remember loop on tabular ML, with sandboxed code-gen and prompt iteration next on the roadmap.

<sub>`pip install iterate-ai` · 304 tests</sub>

</td>
</tr>
</table>

Every repo runs pytest + ruff on each push. 444 tests total, all green.

## Earlier work

| Project | The one number |
|---|---|
| [Legal-Contract-Analyzer](https://github.com/anthonyrodrigues443/Legal-Contract-Analyzer) | TF-IDF + LightGBM blend beats published RoBERTa-large on CUAD clause classification (0.716 vs 0.650 macro-F1) at 12 ms per contract |
| [Deepfake-Audio-Detection](https://github.com/anthonyrodrigues443/Deepfake-Audio-Detection) | 2.41% EER in-domain, benchmarked against the ASVspoof literature |
| [RAG-Noah](https://github.com/anthonyrodrigues443/RAG-Noah-Multi-Modal-LLM-Assistant) | Multi-modal RAG assistant with document Q&A and real-time vision, [live demo](https://rag-noah.streamlit.app/) |

All repositories: [github.com/anthonyrodrigues443](https://github.com/anthonyrodrigues443?tab=repositories)

## Stack

**Languages**

<a href="https://skillicons.dev"><img height="40" alt="Python" src="https://skillicons.dev/icons?i=py&theme=dark"></a>

**AI / ML / Data**

<a href="https://skillicons.dev"><img height="40" alt="PyTorch, TensorFlow, scikit-learn, OpenCV, Anaconda" src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv,anaconda&theme=dark"></a>
<br>
<img alt="Hugging Face" src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black">
<img alt="LangChain" src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white">
<img alt="sentence-transformers" src="https://img.shields.io/badge/sentence--transformers-4B8BBE?style=for-the-badge&logoColor=white">
<img alt="FAISS" src="https://img.shields.io/badge/FAISS-0081CB?style=for-the-badge&logo=meta&logoColor=white">
<img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-337AB7?style=for-the-badge&logoColor=white">
<img alt="CatBoost" src="https://img.shields.io/badge/CatBoost-FFCC00?style=for-the-badge&logoColor=black">
<img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-9ACD32?style=for-the-badge&logoColor=white">
<img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white">
<img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white">

**Tools & Infra**

<a href="https://skillicons.dev"><img height="40" alt="Docker, AWS, FastAPI, Flask, Git, MySQL, Redis, Linux, VS Code, GitHub, GitHub Actions" src="https://skillicons.dev/icons?i=docker,aws,fastapi,flask,git,mysql,redis,linux,vscode,github,githubactions&theme=dark"></a>
<br>
<img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white">

## GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats-sigma-five.vercel.app/api?username=anthonyrodrigues443&show_icons=true&include_all_commits=true&count_private=true&hide=issues,contribs&rank_icon=github&hide_border=true&bg_color=00000000&title_color=58a6ff&icon_color=58a6ff&text_color=8b949e&ring_color=58a6ff">
    <img height="140" alt="Total stars, all-time commits and pull requests" src="https://github-readme-stats-sigma-five.vercel.app/api?username=anthonyrodrigues443&show_icons=true&include_all_commits=true&count_private=true&hide=issues,contribs&rank_icon=github&hide_border=true&bg_color=00000000&title_color=0969da&icon_color=0969da&text_color=57606a&ring_color=0969da">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=anthonyrodrigues443&hide_border=true&background=00000000&stroke=30363d&ring=58a6ff&fire=58a6ff&currStreakNum=c9d1d9&sideNums=c9d1d9&currStreakLabel=8b949e&sideLabels=8b949e&dates=6e7681">
    <img height="140" alt="Contribution streak and total contributions since January 2023" src="https://streak-stats.demolab.com?user=anthonyrodrigues443&hide_border=true&background=00000000&stroke=d0d7de&ring=0969da&fire=0969da&currStreakNum=1f2328&sideNums=1f2328&currStreakLabel=57606a&sideLabels=57606a&dates=6e7681">
  </picture>
</p>
