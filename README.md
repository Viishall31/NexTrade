# NexTrade 📈 — Nifty 50 Market-Regime Research

**Can market-regime classification improve trading decisions?** NexTrade studies this question with a causal Hidden Markov Model (HMM), deep-learning classifiers and out-of-sample backtesting. Its Streamlit dashboard displays **saved research results**; opening it does not retrain models, connect to a broker or execute trades.

[**Explore the Streamlit dashboard**](https://nextrade-vs1.streamlit.app/) · [**Read the full findings**](reports/00_PROJECT_SUMMARY.md)

> **Research conclusion:** The chosen Transformer classified held-out HMM regimes well, but **no realistic ETF strategy was profitable in both unseen periods, and none beat the 6% cash benchmark in either**. Classification accuracy should not be confused with profitable trading. This project is academic research, not investment advice.

## Dashboard preview

The deployed application includes **Overview**, **Regimes**, **Models**, **Replay**, **Trading**, and **Method & limitations** pages. Its plots and tables are interactive on Streamlit Cloud.

[**Open the live NexTrade dashboard**](https://nextrade-vs1.streamlit.app/)

The images below are screenshots **already stored in this repository** (from an academic review); the live application may have newer views.

| Overview | Market regimes |
| --- | --- |
| ![NexTrade overview dashboard](deliverables/review2/figures/dash_overview.png) | ![Nifty 50 regime visualization](deliverables/review2/figures/dash_regimes.png) |

| Replay | Trading analysis |
| --- | --- |
| ![Bar-by-bar replay dashboard](deliverables/review2/figures/dash_replay.png) | ![Trading comparisons dashboard](deliverables/review2/figures/dash_trading.png) |

**At a glance (saved project reports):** 87.9% held-out test accuracy and 81.1% fresh-data accuracy **against HMM-generated regime labels**, rather than future price-direction accuracy. Strategy results and baseline comparisons are explained below.

## Quick start (dashboard)

Requires Python 3 and pip. From the repository root:

```bash
git clone https://github.com/Viishall31/NexTrade.git
cd NexTrade
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
python -m pip install -r dashboard/requirements.txt
python -m streamlit run dashboard/app.py
```

Open the local URL printed by Streamlit (normally **http://localhost:8501**). The dashboard reads the committed `data/`, `reports/` and `config/` artifacts. Commands are documented from repository files and have not been independently executed for this update.

## What the project includes

- **Causal four-state HMM** for bull, bear, sideways and high-volatility regime labels using forward-filtered probabilities.
- **LSTM, CNN–BiLSTM–Attention, and Transformer** classifiers trained to reproduce HMM regime labels.
- **Validation-only model selection** with Optuna tuning and multiple random-seed evaluations.
- **Held-out and later fresh-data evaluation**, plus a 15-minute bar-by-bar simulated replay.
- **Rule-driven ETF/cash backtests** and comparisons against buy-and-hold and an assumed 6% cash return.
- **Interactive Streamlit views** of regimes, models, replay and trading outcomes.

## Research workflow

```mermaid
flowchart TD
    RAW[Nifty 50 price data] --> FEAT[Causal technical features]
    FEAT --> HMM[Train-only Gaussian HMM]
    HMM --> LABEL[Forward-filtered regime labels]
    FEAT --> CLS[LSTM / CNN-BiLSTM / Transformer]
    LABEL --> CLS
    CLS --> VALID[Validation and frozen model selection]
    VALID --> TEST[Held-out and fresh-data evaluation]
    TEST --> BT[Rule-based ETF/cash backtests]
    BT --> DASH[Read-only Streamlit dashboard]
```

## Reported results and interpretation

The table below summarizes **stored project reports**, not freshly reproduced runs.

| Measure | Reported result | Source |
| --- | --- | --- |
| Selected model | Transformer (validation-based selection) | [Project summary](reports/00_PROJECT_SUMMARY.md) |
| Test-year classification accuracy | 87.9% against frozen HMM labels | [Project summary](reports/00_PROJECT_SUMMARY.md) |
| Fresh-period classification accuracy | 81.1% against frozen HMM labels | [Project summary](reports/00_PROJECT_SUMMARY.md) |
| Best realistic ETF system, periods chained | ₹10,82,677 from ₹10,00,000 (CNN–BiLSTM–Attention, Experiment 1) | [Project summary](reports/00_PROJECT_SUMMARY.md) |
| Cash benchmark, periods chained | ₹11,45,107 from ₹10,00,000 | [Project summary](reports/00_PROJECT_SUMMARY.md) |

The HMM labels are **model-derived labels**, not independently observed future market states. High agreement with these labels does not establish an ability to predict profitable trades. The summary also flags a **post-hoc rulebook experiment**, assumptions in futures scenarios, costs and regime-label delays. See the full report before reusing any performance number.

## Data and reproducibility

- Training: April 2015–April 2024, with cleaned training and validation splits.
- Held-out test: May 2024–April 2025.
- Additional fresh period: April 2025–September 2026, using a different data source.
- Feature engineering, HMM, training, replay and trading implementations live in `src/regime/` and `scripts/`.
- The `tests/` folder contains tests for data processing, features, HMM, models, backtesting, rules and tuning.
- Model artifacts and saved results are kept in `models/`, `data/` and `reports/`. Full training requires extra packages and resources beyond the lightweight dashboard dependencies.

### Run the test suite (research environment)

```bash
python -m pip install -r requirements.txt
python -m pytest tests/
```

This test command is a proposed development check; it was not executed in this documentation pass. GPU-heavy training should be treated separately from dashboard usage.

## Repository map

```text
dashboard/      Streamlit read-only visualizations
scripts/        Research pipeline steps (cleaning → evaluation → trading)
src/regime/     Core data, HMM, ML and backtest code
tests/          Research pipeline tests
config/         Experiment configuration
data/           Raw/processed research artifacts
models/         Saved model artifacts
reports/        Metrics, figures, method notes and conclusions
colab/          Notebook-based training artifacts
deliverables/   Academic reviews and presentations
```

## Limitations and responsible use

- Not a live trading application, broker execution system or financial recommendation.
- Simulated and historical outcomes are not evidence of future returns.
- A later rule-design stage was informed by test results and is therefore not fully independent.
- Fresh-data measurements depend on source conventions and the fixed model selection process.
- Some artifacts are large; clone size may be substantial.

**Author:** [Vishal Singh](https://github.com/Viishall31) · Academic machine learning and quantitative research project.
