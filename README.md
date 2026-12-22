# Abdelouahed Tahri: Machine Learning Engineer (LLMs, Time-Series Forecasting, NLP)

**MSc Artificial Intelligence @ CentraleSupélec (Paris) · Engineering @ École Centrale Casablanca**

I build and evaluate ML systems end to end: **LLM agents and RAG**, **time-series forecasting**, **low-resource NLP** (Moroccan Darija, Arabic, French) and **graph learning**. My habit is to fix the evaluation protocol before running experiments: out-of-sample tests, leakage checks, honest baselines.

🎯 **Open to a 5–6 month research / R&D internship from May 2027** · 🏁 Hackathons welcome

[![Website](https://img.shields.io/badge/Website-qudotcom.github.io-222222?logo=githubpages&logoColor=white)](https://qudotcom.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdelouahed--tahri--ai-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdelouahed-tahri-ai)
[![Email](https://img.shields.io/badge/Email-abdelouahed.tahri%40student--cs.fr-D14836?logo=gmail&logoColor=white)](mailto:abdelouahed.tahri@student-cs.fr)
[![SSRN](https://img.shields.io/badge/SSRN-preprint-1F4E79)](https://ssrn.com/abstract=7677118)

---

### ⚡ What I bring to a build

| | |
|---|---|
| 📈 **Forecasting** | [**Timestral vs RTE**](https://github.com/qudotcom/timestral-vs-rte): Mistral's Timestral beats the French grid operator's official day-ahead demand forecast (**808 vs 1,216 MW MAE**) in a pre-registered backtest on ClickHouse. Also GDP **nowcasting** at the Central Bank of Morocco (Reservoir Computing RNN, **+25% accuracy** over statistical baselines) and a **leakage-safe backtesting engine** evaluated out of sample across 121 cohorts ([SSRN preprint](https://ssrn.com/abstract=7677118)) |
| 🤖 **LLM apps & agents** | **RAG** over a curated knowledge base, with English–Darija translation checked by back-translation ([Zelig](https://github.com/qudotcom/tourism-ai)), and **on-device LLM inference** with llama.cpp on Android ([Macaroon](https://github.com/qudotcom/macaroon-app)) |
| 🗣️ **Multilingual NLP** | Owned the **Moroccan Darija** component of a production voice-AI system: heavy code-switching and no standard spelling |
| 🧮 **Optimization** | **CP-SAT** finds the known optimum on the FT06 and FT10 job-shop benchmarks ([live demo](https://jsp-eta.vercel.app)), and a multi-objective staffing **MILP** solved with Gurobi ([DMP](https://github.com/qudotcom/DMP)) |
| 🚀 **Shipping fast** | Hackathon MVP ([ExoVision AI](https://github.com/qudotcom/exovision-ai)), Dockerized APIs, deployed demos, tested code (1,200+ tests in Macaroon) |

### 🔬 Current research

**Self-supervised learning on dynamic (temporal) graphs**, CVN lab, CentraleSupélec (2026–2027)
- A reproducible benchmark for contrastive and generative dynamic-graph SSL models, with the evaluation protocol fixed before any experiment
- A synthetic graph generator with tunable temporal heterophily, smoothness, feature noise, sparsity and unseen nodes, to isolate what drives each performance gap
- Node classification and link prediction with PyTorch Geometric on Slurm · target venue: NeurIPS / ICLR

### 💼 Experience

- **ML Intern, Conversational AI: CRSC (deployed at BMCI Bank)** · May–Aug 2026<br>
  Owned the Moroccan Darija language component of a voice AI system that trains bank sales teams.
- **Data Science & Modelling Intern: Bank Al-Maghrib (Central Bank of Morocco)** · Jul–Aug 2025<br>
  GDP nowcasting with Reservoir Computing: preprocessing, feature engineering, tuning and evaluation. **+25% accuracy** over classical baselines; dashboard and results presented to senior management.
- **President: Centrale Quanta Club, École Centrale Casablanca** · 2025–2026<br>
  Led student research projects, technical conferences and ML workshops.

### 🔭 Featured projects

**AI and forecasting**

| Project | What it does | Stack |
|---|---|---|
| [**timestral-vs-rte**](https://github.com/qudotcom/timestral-vs-rte) | Day-ahead French electricity demand: **Mistral Timestral** (zero-shot, CPU) vs **RTE's official J-1 forecast**. Pre-registered protocol, leakage-safe contexts queried from **ClickHouse**, SQL metrics, live next-day forecast, Mistral operator brief traced in **Langfuse** | Timestral · ClickHouse/chDB · Langfuse · Mistral API · pandas |
| [**Zelig: tourism-ai**](https://github.com/qudotcom/tourism-ai) | Travel assistant for Morocco: answers grounded in a curated knowledge base, **English–Darija translation** with a back-translation check, trip ideas, and a city safety scan on request | LangChain · HuggingFace · Gemini · ChromaDB · FastAPI · React |
| [**macaroon-app**](https://github.com/qudotcom/macaroon-app) | Offline-first companion running an **on-device LLM** (llama.cpp via JNI on Android). AES-GCM encrypted backups, EN/FR/AR with RTL, 1,200+ tests | JavaScript · Capacitor · Kotlin · C++ |
| [**exovision-ai**](https://github.com/qudotcom/exovision-ai) | Hackathon MVP: a web app around a LightGBM classifier of Kepler exoplanet candidates | LightGBM · Flask |

**Optimization**

| Project | What it does | Stack |
|---|---|---|
| [**job-shop-scheduler**](https://github.com/qudotcom/job-shop-scheduler) · [demo](https://jsp-eta.vercel.app) | Exact **CP-SAT** solver against a **genetic algorithm** written from scratch, on interactive Gantt charts. CP-SAT finds the known optimum on FT06 and FT10 | OR-Tools · Flask · Plotly |
| [**DMP**](https://github.com/qudotcom/DMP) | Multi-objective staffing **MILP**: every non-dominated plan for profit, workload and project duration, found by epsilon-constraint. Team project | Gurobi · Python |

**Quantum**

| Project | What it does | Stack |
|---|---|---|
| [**QLP-SOLVER**](https://github.com/qudotcom/QLP-SOLVER) | **HHL, VQLS and an adiabatic method** for a bar under load, simulated with linear algebra and compared with a classical LU solver. Team project | NumPy · SciPy · FastAPI · Docker |
| [**quantum-chess-arena**](https://github.com/qudotcom/quantum-chess-arena) | Quantum chess for the Centrale Quanta club: split and merge moves, measured captures, an AI opponent and knockout tournaments | FastAPI · SQLAlchemy · JavaScript |
| [**quantum-ml-notebooks**](https://github.com/qudotcom/quantum-ml-notebooks) | **Variational quantum classifier** on the two-moons dataset (84.6% on held-out points), and a classical MNIST network in PyTorch | PennyLane · PyTorch |

### 📄 Publications

- **Systematic strategy backtesting and validation framework**: a reproducible Python backtesting engine with explicit data-leakage protection and out-of-sample evaluation across 121 cohorts. Preprint on [SSRN](https://ssrn.com/abstract=7677118).

### 🛠️ Skills

- **LLMs & NLP:** RAG · agents · LangChain · HuggingFace Transformers · ChromaDB · llama.cpp / GGUF · low-resource & multilingual NLP
- **Forecasting & ML:** time-series forecasting · nowcasting · backtesting · out-of-sample validation · PyTorch · PyTorch Geometric · TensorFlow · scikit-learn · LightGBM · pandas · NumPy
- **Optimization:** Google OR-Tools (CP-SAT) · Gurobi (MILP) · genetic algorithms · Qiskit · PennyLane
- **Engineering:** Python · FastAPI · Docker · REST APIs · Slurm · Git · JavaScript

### 🎓 Education

- **MSc Artificial Intelligence**: CentraleSupélec, Université Paris-Saclay · 2026–2027
- **Diplôme d'Ingénieur, AI & Digital Transformation**: École Centrale Casablanca · 2024–2027
- **CPGE MP**: Lycée Omar Ibn Al-Khattab, Meknès · 2022–2024

🌍 Arabic (native) · French (C1) · English (professional) · 🏆 Pre-Plancks physics competition: 4th (2024) and 8th (2025) nationally
