# Robust PCA for Limit Order Book Anomaly Detection
COE 352 Advanced Scientific Computation, Fall 2026. Group 6: Arav Patel, Krushna Dash, Arhaan Nisar.

We split a time-by-feature order book matrix `M` into a low-rank part `L` and a sparse part `S` with Principal Component Pursuit (implemented in NumPy), and compare it with PCA and Mahalanobis scoring on controlled injected anomalies. Scores flag statistical anomalies only. They do not establish manipulation or intent.

**Status:** computational work complete, under review. Report and slides not yet written.

## Setup
Tested with Python 3.12.2, NumPy 1.26.4, Pandas 2.2.2, Matplotlib 3.9.2, threadpoolctl 3.5.0, and Jupyter.

```bash
pip install numpy pandas matplotlib threadpoolctl jupyter
```

## Data
Official LOBSTER sample: AAPL, June 21, 2012, 5 levels.
Source: https://php.lobsterdata.com/info/DataSamples.php (format: https://php.lobsterdata.com/info/DataStructure.php).

The raw files are not committed. From the repository root:

```bash
mkdir -p data/AAPL_2012-06-21_5
curl -L -o data/AAPL_2012-06-21_5/sample.zip https://php.lobsterdata.com/info/sample/LOBSTER_SampleFile_AAPL_2012-06-21_5.zip
unzip data/AAPL_2012-06-21_5/sample.zip -d data/AAPL_2012-06-21_5
```

File names, dimensions, and checksums are listed in `data/README_source.txt`.

## Running
Open `COE352_Final_Project.ipynb` from the repository root and use Restart and Run All, or:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1500 COE352_Final_Project.ipynb
```

A full run takes about 5 minutes and rewrites `figures/`. Random seeds are fixed. Runtime measurements differ between runs and machines, so `penaltyGrowth.png`, `randomizedSVD.png`, and the timing columns of `randomizedSVDTable.csv` change.

## Files
- `COE352_Final_Project.ipynb` — all computation: PCP and synthetic validation, order book features, spectra, PCA/Mahalanobis/PCP comparison, anomaly experiments, sensitivity studies, randomized SVD benchmark
- `data/` — local data and source notes
- `figures/` — plots and tables written by the notebook
- `PROJECT_PROGRESS.md` — results, limitations, and status
- `AGENTS.md`, `CLAUDE.md` — project conventions for development tools

## Main findings (one stock, one trading day)
- On synthetic data, PCP recovers rank-2 matrices accurately in most trials; recovery degrades as rank or corruption grows.
- On AAPL windows the sparse component is dense at the standard `lambda`.
- Mahalanobis scoring does better than RPCA at the standard `lambda` on small feature spikes.
- Window-fitted PCA absorbs large spikes into its principal components.
- Liquidity withdrawals are close to random ranking for every method.
- Long coherent blocks are partly absorbed into `L` by RPCA.
- Top-of-book weighting helps level-1 spikes and hurts deeper levels.
- No single `lambda` is best. Randomized SVD offers little gain on 20 columns.

## References
- Candès, Li, Ma, Wright, *Robust Principal Component Analysis?* (2011), https://arxiv.org/abs/0912.3599
- Lin, Chen, Ma, *The Augmented Lagrange Multiplier Method for Exact Recovery of Corrupted Low-Rank Matrices* (2010), https://arxiv.org/abs/1009.5055
- COE 352 course notes (Prof. Tan Bui-Thanh), Chapters 2, 3, 5, 12, 14
