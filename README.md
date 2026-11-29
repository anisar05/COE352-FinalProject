# Robust PCA for Limit Order Book Anomaly Detection

**Team 6 · Arav Patel, Krushna Dash, and Arhaan Nisar**

This project uses Robust Principal Component Analysis (RPCA) to flag unusual changes in displayed liquidity and quotes. It asks which limit order book anomalies benefit from a sparse decomposition, and whether randomized singular value decomposition (SVD) speeds up the detector.

The [project notebook](Team6_Robust_PCA_LOB.ipynb) contains the data pipeline, detectors, experiments, and plots. It runs end to end on simulated data without a download.

## Quick start

Open Terminal in the folder containing the notebook. On macOS or Linux, run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn threadpoolctl
jupyter lab Team6_Robust_PCA_LOB.ipynb
```

In JupyterLab, select **Run → Run All Cells**. The default configuration leaves `MESSAGE_CSV` and `ORDERBOOK_CSV` unset, which generates the seeded simulated order book. Keep the local `.venv/` directory out of Git.

### Run with LOBSTER data

Download and extract a matched message and order-book CSV pair for the same ticker, date, and depth. Use the 10-level AAPL sample for the default configuration. [LOBSTER sample files](https://php.lobsterdata.com/info/DataSamples.php)

In the first code cell, update the paths to match the extracted filenames:

```python
MESSAGE_CSV = "data/aapl_message_10.csv"
ORDERBOOK_CSV = "data/aapl_orderbook_10.csv"
LEVELS = 10
```

Run all cells again. The loader aligns the two files by row, samples the latest available snapshot each second, and selects a continuous span of valid snapshots. The evaluation injects labeled events into copies of those snapshots and inspects peaks in the untouched test interval separately.

## Methods

- **Features.** At each second, compute the bid and ask distances from midprice in basis points and the log-transformed depth at each level. At 10 levels, this gives 40 features. Fit the feature scaling on the training split.
- **Robust PCA.** Apply Principal Component Pursuit (PCP) with an inexact augmented Lagrangian solver to each trailing 128-second window. Decompose the window into a low-rank background and sparse deviations. Score the newest snapshot by the mean absolute magnitude of its sparse deviations.
- **Baselines.** Compare PCP against ordinary PCA reconstruction error and feature-wise deviations from a rolling median scaled by the median absolute deviation (MAD).
- **Evaluation.** Recover known components under scattered and contiguous synthetic corruptions. On held-out order book snapshots, compare detectors on matching injections of localized depth bursts, one-sided depth withdrawals, and spread widening. Set detector thresholds using untouched validation data before test scoring.
- **Solver benchmark.** Compare exact and randomized SVD inside PCP using identical windows at 10, 30, and 50 book levels. Measure runtime, convergence, and agreement between recovered sparse components.

## Results

The results below come from the **simulated order book**. Average precision is averaged across three injection seeds. An event is detected if an alert fires while it is active.

| Detector | Average precision | Events detected |
|---|---:|---:|
| Exact PCP | 0.781 | 14/18 |
| Randomized PCP | 0.781 | 14/18 |
| Ordinary PCA | 0.405 | 12/18 |
| Median/MAD | 0.650 | 9/18 |

Exact PCP detected four of six localized depth bursts versus one of six for ordinary PCA. Ordinary PCA detected five of six spread-widening events versus four of six for exact PCP. In the separate recovery experiment, mean relative low-rank error rose from 2.6% with scattered corruptions to 13.1% with contiguous blocks of the same size. Randomized PCP matched exact PCP's detection metrics to the reported precision and ran slower at all three benchmark depths.

These experiments characterize performance under controlled injections. Market performance still needs validation across real sessions. An alert identifies an unusual book state for review and does not establish manipulative intent.

## References

- Candès et al. [Robust Principal Component Analysis?](https://arxiv.org/abs/0912.3599)
- Lin et al. [The Augmented Lagrange Multiplier Method for Exact Recovery of Corrupted Low-Rank Matrices](https://arxiv.org/abs/1009.5055)
- Halko et al. [Finding Structure with Randomness](https://arxiv.org/abs/0909.4061)
- LOBSTER. [Order book and message file format](https://php.lobsterdata.com/info/DataStructure.php)
