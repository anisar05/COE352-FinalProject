# Robust PCA for Limit Order Book Anomaly Detection
COE 352 Advanced Scientific Computation, Fall 2026. Group 6: Arav Patel, Krushna Dash, Arhaan Nisar.

We split a time-by-feature order book matrix `M` into a low-rank part `L` and a sparse part `S` with Principal Component Pursuit (implemented in NumPy), and compare it with PCA and Mahalanobis scoring on controlled injected anomalies. Scores flag statistical anomalies only. They do not establish manipulation or intent.

**Status:** one authoritative notebook, report, and presentation. Under group review.

## Setup
Tested on macOS with Anaconda Python 3.12.2 and the `python3` kernel (Python 3, ipykernel). Install the tested packages in a Python 3.12.2 environment and select that environment's kernel.

```bash
python -m pip install numpy==1.26.4 pandas==2.2.2 matplotlib==3.9.2 threadpoolctl==3.5.0 \
  jupyter==1.0.0 nbconvert==7.16.4 ipykernel==6.28.0 ipython==8.27.0 matplotlib-inline==0.1.6
python -m ipykernel install --sys-prefix --name python3 --display-name "Python 3 (ipykernel)"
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
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=1500 COE352_Final_Project.ipynb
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
- On AAPL windows, the sparse component is dense at the standard `lambda`. All 3,090 anomaly-study PCP runs met the reconstruction residual tolerance, and the largest relative duality gap was 0.383%. The diagonal validation example shows why residual tolerance alone cannot certify objective accuracy.
- With row scores, Mahalanobis has median AP 0.807 at spike magnitude 2, compared with 0.708 for window PCA and 0.353 for standard RPCA. Mahalanobis and standard RPCA both reach 1.000 at magnitudes 4 and 8. Mahalanobis has the highest or tied median AP in 8 of 13 descriptive settings.
- Window-fitted PCA absorbs large spikes into its principal components.
- Liquidity withdrawal detection is weak. The two designs have expected random AP of 0.0373 (two 3-event intervals) and 0.0504 (one 10-event interval). Some 90% cuts raise AP above those references, but median precision@K is zero at both cuts, for both designs, and for every method in the 300-event study.
- Long coherent blocks are partly absorbed into `L` by RPCA.
- In the within-method comparison, top-of-book weighting helps level-1 spikes on average and hurts deeper levels for standard RPCA.
- No single `lambda` is best. Randomized SVD offers little gain on 20 columns.

## Support layout
The same 256 signed corruptions were placed either at scattered positions or in one 16×16 block of a 128×40 matrix (36 solves). Mean relative error in `L` rose from 1.8% to 7.5% and in `S` from 2.6% to 10.7%; the block was worse in all 18 matched pairs. This changes where the errors are. The coherent versus random-sign study changes their signs on a fixed support. See [the figure](figures/supportLayout.png).

## Team contributions recorded in the repository
- Arav Patel committed the AAPL pipeline, experiments, report, and slides.
- Arhaan Nisar originated the support-layout experiment (adapted into the notebook with the verified solver and paired signs), a trailing-window monitoring prototype, and a benchmark of randomized SVD inside PCP.
- Other contribution statements, including Krushna Dash's, are pending confirmation by all members.

### Earlier prototype (kept in Git history)
Commit `6c53471` holds Arhaan's original notebook, report, and README. To read them:

```bash
git show 6c53471:code/Team6_Robust_PCA_LOB.ipynb > /tmp/prototype.ipynb
git show 6c53471:README.md
```

It runs on a **simulated** order book with trailing windows, prior-only PCA, a median/MAD baseline, validation-calibrated alert thresholds, episode recall, conditional detection delay, and randomized SVD inside PCP (slower than exact PCP on its simulated books, with some convergence failures at the narrowest width). It asks when to raise an alert, while this study ranks injected rows retrospectively on real AAPL data. Its numbers are not comparable with ours and are not combined with them.

## Figures and tables

- [Spike detection](figures/spikeDetection.png), [withdrawal detection by interval design](figures/withdrawalDetection.png), and [coherent versus random-sign block detection](figures/coherentDetection.png) are standalone panels.
- [Summary table](figures/summaryTable.csv) includes row-score AP, precision@K, prevalence, and matched expected random AP. Prevalence also gives constant-score AP and expected random precision@K.
- [Synthetic recovery](figures/syntheticRecovery.png), [singular spectra](figures/singularSpectrum.png), [clean decomposition](figures/cleanDecomposition.png), [depth weighting](figures/weightingByLevel.png), [lambda sensitivity](figures/lambdaSensitivity.png), and [window-size sensitivity](figures/windowSize.png) provide the supporting results.
- [Randomized SVD figure](figures/randomizedSVD.png) and [benchmark table](figures/randomizedSVDTable.csv) summarize the standalone benchmark.

## References
- Candès, Li, Ma, Wright, *Robust Principal Component Analysis?*, Journal of the ACM 58(3), 2011, https://doi.org/10.1145/1970392.1970395 ([preprint](https://arxiv.org/abs/0912.3599))
- Lin, Chen, Ma, *The Augmented Lagrange Multiplier Method for Exact Recovery of Corrupted Low-Rank Matrices* (2010), https://arxiv.org/abs/1009.5055
- COE 352 course notes (Prof. Tan Bui-Thanh), §2.9 (norms), Theorem 3.4.1 (optimal truncation), §§3.6–3.7 (energy and ranks), §5.2 (centered PCA), Theorem 5.5.1 (spectral-norm perturbation bound for arbitrary additive noise), Chapter 6 (regularization), §§12.3 and 12.6 (randomized SVD and costs), and Theorem 14.3.1 (SVT).
