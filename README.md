# Anush Ragav V S

**AI/ML Student & Quantitative Finance Explorer | Low-Latency GPU Systems, Algorithmic Trading & Applied ML**

[Portfolio](https://main.d1ubsrtqdn4aew.amplifyapp.com/) · [LinkedIn](https://www.linkedin.com/in/anush-ragav-v-s-a90777415/) · [GitHub](https://github.com/anushragav-vs)

## About Me

I am a first-year B.E. Computer Science and Engineering (AI/ML) student at K. S. Rangasamy College of Technology.

I combine 4 years of practical independent experience in the Forex market and 4 years of data/image analysis work on Amazon Mechanical Turk with focused study in Python, GPU systems optimization, mathematics, statistics, and quantitative finance. My goal is to build systems that are fast, measurable, and grounded in disciplined experimentation.

## Featured Quant & Systems Projects

### [Qwen3.5-0.8B Low-Latency GPU Inference Engine](https://github.com/anushragav-vs/qwen-gdn-triton-inference)

IICPC Winter AI Hackathon — Track 2: GPU Inference Optimisation

- Reduced single-token autoregressive decode latency by **4.92x**, from **39.19 ms to 7.96 ms**, and achieved a **1.84x end-to-end geometric-mean speedup** on NVIDIA Tesla T4 using power-of-2 Bucketed CUDA Graphs and a unified GPU memory pool.
- Engineered 5 custom OpenAI Triton kernels:
  - `conv1d_prefill`: **20.37x speedup**
  - `gated_rmsnorm`: **7.67x speedup**
  - `conv1d_decode`: **6.10x speedup**
  - `gdn_decode` at batch size 1: **6.67x speedup**
  - `gdn_prefill`: **1.49x speedup** using a numerically stable 2-level 4x8 block WY solver on fp16 Tensor Cores
- Preserved **99.07% tie-aware top-1 numerical agreement** across 24 hybrid Gated DeltaNet + GQA layers (**KL: 7.84e-4**) using fp32 recurrent state accumulation and active-length online-softmax decode attention.

### [SignalFlow-AI](https://github.com/anushragav-vs/SignalFlow-AI)

Real-time financial-news filtering and market-intelligence system designed around confidence-aware routing and auditable ML decisions.

- Architecture: live RSS ingestion → SHA-256 deduplication → local Strands Decider 2B classification → confidence-policy routing → optional Gemini 3.5 synthesis.
- Routes noise/neutral headlines locally, sends low-confidence items below 0.80 to a persistent SQLite human-review queue, and escalates high-conviction signals for institutional-style research dossiers.
- Adds smart ticker detection, 6-dimension market-impact scoring, live market quotes, rule-based alerts, and an interactive React/TypeScript dashboard.
- Benchmark on 8 sample headlines: avoided **62.5% of cloud LLM calls**, locally filtered 50%, quarantined 12.5% for human review, and reduced estimated cloud spend by 62.5%.
- Implemented 67 passing backend Pytest tests and 12 passing frontend Vitest tests.

**Stack:** Python, FastAPI, SQLite, Strands Decider 2B, Google Gemini 3.5, PyTorch, React 19, TypeScript, Vite

### [Moving Average Crossover Backtester](https://github.com/anushragav-vs/ma-crossover-backtester)

Quantitative strategy backtesting engine for Moving Average Crossover versus Buy-and-Hold on 10 years of daily GOOG data (2015–2024).

- Implemented baseline and filtered crossover strategies, in-sample/out-of-sample parameter optimization, RSI confirmation, transaction-cost sensitivity, year-by-year walk-forward analysis, and volatility-based position sizing.
- Final volatility-scaled version: **11.15% CAGR**, **0.82 Sharpe**, and **-15.28% maximum drawdown** versus Buy-and-Hold's **21.01% CAGR**, **0.82 Sharpe**, and **-44.60% maximum drawdown**.
- Added explicit next-day signal execution to reduce look-ahead bias and tests calendar-year walk-forward behavior over the 2016–2024 period.
- Surfaces equity curves, performance metrics, and version comparisons; documented limitations include a single asset and the absence of final live transaction costs and slippage.

**Stack:** Python, pandas, NumPy, Matplotlib, yfinance

## Technical Skills

### Languages & Core

- Python
- SQL/Data Processing
- Git

### GPU & Low-Latency Systems

- PyTorch
- OpenAI Triton
- CUDA Graphs
- Mixed-Precision Optimization (`fp32` / `bf16` / `fp16`)
- Kernel Profiling

### Quantitative & Data Science

- NumPy
- pandas
- Matplotlib
- Backtesting
- Statistical & Financial Data Analysis

### Tools

- Linux/Cloud GPUs (Kaggle/Colab)
- GitHub
- VS Code

## Current Focus

- Low-latency systems engineering: GPU kernels and C++ fundamentals
- Quantitative finance, probability, and algorithmic strategy backtesting
- Mathematical foundations of machine learning and linear attention
