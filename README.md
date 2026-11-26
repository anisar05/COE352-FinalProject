# Robust PCA for Limit Order Book Anomaly Detection
COE 352 Advanced Scientific Computation, Group 6: Arav Patel, Krushna Dash, Arhaan Nisar.

We split a time-by-feature order book matrix `M` into low-rank `L` and sparse `S` with Principal Component Pursuit, and compare it with classical PCA on controlled injected anomalies. Scores flag statistical anomalies only, not manipulation.

**Status:** PCP solver and synthetic validation done. Real data not yet loaded.

## Setup
Python 3.12 with NumPy, Matplotlib, and Jupyter.

## Data
Official LOBSTER samples: https://php.lobsterdata.com/info/DataSamples.php (format: https://php.lobsterdata.com/info/DataStructure.php). Place the paired message and orderbook files in `data/`. Raw data is not committed.

## Files (planned)
- `COE352_Final_Project.ipynb` — main computation
- `data/` — local data
- `figures/` — saved plots
- `AGENTS.md`, `PROJECT_PROGRESS.md` — project rules and status

## Running
Open `COE352_Final_Project.ipynb` in Jupyter and use Restart and Run All, or:

```bash
jupyter nbconvert --to notebook --execute --inplace COE352_Final_Project.ipynb
```
