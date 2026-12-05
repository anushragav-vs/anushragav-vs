## Delivery pipeline

<p align="center">
  <img src="https://www.gitskins.com/api/section/hero?username=anushragav-vs&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291771286%3Fu%3De7d22fc86b806b4d1769171c255ec106b71395cc%26v%3D4" alt="anushragav-vs hero visual" />
</p>

**Anush Ragav V S** · AI/ML Student & Quantitative Finance Explorer | Low-Latency GPU Systems, Algorithmic Trading & Applied ML

<p align="center">
  <a href="https://main.d1ubsrtqdn4aew.amplifyapp.com/"><img src="https://img.shields.io/badge/PORTFOLIO-111827?style=for-the-badge&logo=googlechrome&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/anush-ragav-v-s-a90777415/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/anushragav-vs"><img src="https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

## Operating principles

<pre><code>ROLE        = Low-Latency GPU Systems & Quantitative Finance Explorer
LOCATION    = India
PUBLIC_REPOS = 10
COMMUNITY   = 0 followers</code></pre>

First-year B.E. CSE (AI/ML) student at K. S. Rangasamy College of Technology. Combining 4 years of practical independent experience in the Forex market and 4 years of data/image analysis work on Amazon Mechanical Turk with rigorous foundations in Python, GPU systems optimization, mathematics, statistics, and quantitative finance.

**Current Focus**

- Low-latency systems engineering (GPU kernels & C++ fundamentals)
- Quantitative finance, probability, and algorithmic strategy backtesting
- Mathematical foundations of machine learning & linear attention

## Infrastructure shipped

<p align="center">
  <img src="https://www.gitskins.com/api/section/projects?username=anushragav-vs&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291771286%3Fu%3De7d22fc86b806b4d1769171c255ec106b71395cc%26v%3D4" alt="anushragav-vs projects visual" />
</p>

### [Qwen3.5-0.8B Low-Latency GPU Inference Engine](https://github.com/anushragav-vs/qwen-gdn-triton-inference)

*IICPC Winter AI Hackathon (Track 2: GPU Inference Optimisation)*

- Cut single-token autoregressive decode latency by **4.92x (39.19 ms to 7.96 ms)** and achieved a **1.84x end-to-end geometric-mean speedup** on NVIDIA Tesla T4 using power-of-2 Bucketed CUDA Graphs sharing a unified GPU memory pool.
- Engineered 5 custom fused OpenAI Triton kernels achieving **20.37x** (`conv1d_prefill`), **7.67x** (`gated_rmsnorm`), **6.10x** (`conv1d_decode`), **6.67x** (`gdn_decode` at B=1), and **1.49x** (`gdn_prefill` via a numerically stable 2-level 4x8 block WY solver on fp16 Tensor Cores) speedups.
- Preserved **99.07% tie-aware top-1 numerical agreement** (`KL = 7.84e-4`) across 24 hybrid Gated DeltaNet + GQA layers using fp32 recurrent state accumulation and active-length online-softmax decode attention.

### [SignalFlow-AI](https://github.com/anushragav-vs/SignalFlow-AI)

*Two-Tier Financial News & Market-Intelligence Pipeline*

- Deployed `Strands Decider 2B` locally on CPU (~950 ms at $0.00 edge cost) with SHA-256 deduplication and confidence-policy routing before escalating high-conviction signals to Google Gemini 3.5 for 8-factor institutional research dossiers.
- Achieved a **62.5% reduction in cloud LLM API calls and spend**, quarantining low-confidence (<0.80) items into a persistent SQLite audit queue with a real-time FastAPI + React/TypeScript dashboard backed by Pytest and Vitest suites.

### [Moving Average Crossover Backtester](https://github.com/anushragav-vs/ma-crossover-backtester)

*Systematic Equity Strategy Backtesting Engine*

- Built an end-to-end Python backtesting pipeline on 10 years of daily GOOG data (Yahoo Finance) with strict next-day execution to prevent look-ahead bias, walk-forward validation, RSI filtering, and volatility-scaled sizing.
- Reduced maximum drawdown from `-44.60%` (Buy-and-Hold) down to **`-15.28%`** (`0.82` Sharpe, `11.15%` CAGR on the volatility-scaled model), documenting realistic trend-following risk/return trade-offs.

## Uptime in motion

<p align="center">
  <img src="https://www.gitskins.com/api/section/heatmap?username=anushragav-vs&theme=github-dark" alt="anushragav-vs contribution activity" />
</p>

## Service signals

<p align="center">
  <img src="https://www.gitskins.com/api/section/stats?username=anushragav-vs&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291771286%3Fu%3De7d22fc86b806b4d1769171c255ec106b71395cc%26v%3D4" alt="anushragav-vs stats visual" />
</p>

<p><code>140 contributions</code> · <code>1 day streak</code></p>

## Platform toolkit

**Languages & Core**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Bash/Shell](https://img.shields.io/badge/Bash%2FShell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**GPU & Low-Latency Systems**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![OpenAI Triton](https://img.shields.io/badge/OpenAI_Triton-412991?style=for-the-badge&logo=openai&logoColor=white) ![CUDA Graphs](https://img.shields.io/badge/CUDA_Graphs-76B900?style=for-the-badge&logo=nvidia&logoColor=white) ![Mixed Precision fp32/bf16/fp16](https://img.shields.io/badge/Mixed_Precision_fp32%2Fbf16%2Ffp16-111827?style=for-the-badge&logo=nvidia&logoColor=76B900) ![Kernel Profiling](https://img.shields.io/badge/Kernel_Profiling-111827?style=for-the-badge&logo=nvidia&logoColor=76B900)

**Quantitative & Data Science**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white) ![Backtesting](https://img.shields.io/badge/Backtesting-111827?style=for-the-badge&logo=quantconnect&logoColor=white) ![Statistical Analysis](https://img.shields.io/badge/Statistical_Analysis-111827?style=for-the-badge&logo=plotly&logoColor=white)

**Backend & Cloud Tooling**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white) ![Linux / Cloud GPUs (Kaggle & Colab)](https://img.shields.io/badge/Linux_Cloud_GPUs_Kaggle_Colab-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

## Keep it moving

<p align="center">
  <img src="https://www.gitskins.com/api/section/social?username=anushragav-vs&theme=github-dark&avatar=https%3A%2F%2Favatars.githubusercontent.com%2Fu%2F291771286%3Fu%3De7d22fc86b806b4d1769171c255ec106b71395cc%26v%3D4" alt="anushragav-vs social visual" />
</p>

<a href="https://github.com/anushragav-vs">GitHub</a> · <a href="https://main.d1ubsrtqdn4aew.amplifyapp.com/">Portfolio Website</a> · <a href="https://www.linkedin.com/in/anush-ragav-v-s-a90777415/">LinkedIn</a>

<p align="center"><sub>Anush Ragav V S · <a href="https://www.gitskins.com/readme-generator?template=community-devops-remix-7hq3">DevOps Remix</a> template by <a href="https://www.gitskins.com/creators/thisisohan">@thisisohan</a>, a remix of <a href="https://www.gitskins.com/readme-generator?template=devops">DevOps</a> by GitSkins · generated with <a href="https://www.gitskins.com/readme-generator">GitSkins</a></sub></p>
