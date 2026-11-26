# Robust PCA for Limit Order Book Anomaly Detection
COE 352 Advanced Scientific Computation, Group 6: Arav Patel, Krushna Dash, Arhaan Nisar.

We split a time-by-feature order book matrix `M` into low-rank `L` and sparse `S` with Principal Component Pursuit, and compare it with classical PCA on controlled injected anomalies. Scores flag statistical anomalies only, not manipulation.

**Status:** PCP validated on synthetic data; AAPL sample loaded, features built, spectra analyzed, PCA/Mahalanobis/PCP run on clean windows; spike, liquidity-withdrawal, persistent-block, window-size, and natural-event studies run. Report and slides not yet written.

## Setup
Python 3.12 with NumPy, Pandas, Matplotlib, threadpoolctl, and Jupyter.

## Data
Official LOBSTER samples: https://php.lobsterdata.com/info/DataSamples.php (format: https://php.lobsterdata.com/info/DataStructure.php). We use AAPL, June 21, 2012, 5 levels. Download instructions, file names, dimensions, and checksums are in `data/README_source.txt`. Raw data is not committed.

## Files (planned)
- `COE352_Final_Project.ipynb` — main computation (run from the repository root)
- `data/` — local data
- `figures/` — saved plots
- `AGENTS.md`, `PROJECT_PROGRESS.md` — project rules and status

## Running
Open `COE352_Final_Project.ipynb` in Jupyter and use Restart and Run All, or:

```bash
jupyter nbconvert --to notebook --execute --inplace COE352_Final_Project.ipynb
```
