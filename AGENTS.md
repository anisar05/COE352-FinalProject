# AGENTS.md — shared instructions (Claude Code and Codex)

Read this file, then `PROJECT_PROGRESS.md`. Do not redesign or restart the project. Do not reread all reference files.

## Project
UT Austin COE 352 (Prof. Tan Bui-Thanh), Group 6: Arav Patel (`aravp4`), Krushna Dash, Arhaan Nisar.
**Robust PCA for Limit Order Book Anomaly Detection**, model `M = L + S`.
Question: when does RPCA separate injected LOB anomalies better than classical PCA, and when does it fail?
- Internal deadline: Sunday night, Nov 29, 2026. Presentation: Dec 7, 15 min max, all members speak. Report: 6 pages excluding figures/references, due 4 p.m. last class day on Canvas (verify date).
- Rubric: problem 10, state of the art 20, contributions 50, results/discussion 20, plus future work. Grade = 90% presentation + 10% report.
- Detect statistical anomalies only. Never claim spoofing, fraud, intent, online detection delay, a new RPCA algorithm, or a guaranteed speedup.

## Source priority
Reference files live in the parent folder (`../`). Read them there; never copy them into this repository. All code, shared files, Git operations, and deliverables stay here.
1. `352FinalProject_announcement.png` 2. `COE 352 Proposal (1).pdf` 3. Course textbook PDF 4. `AravCOE352_HW6_code.ipynb` (code cells) 5. HW knowledge base 6. `COE352_RPCA_Final_Project_Master_Brief.md` (blueprint, not a requirement). Never process the brief's PDF/DOCX or the HW6 PDF.

## Contributions, in priority order
- A. PCP from scratch (NumPy, IALM): soft threshold, SVT, L, S, Y updates, residuals. Synthetic validation reporting L and S recovery errors.
- B. LOBSTER (primary; FI-2010 backup), 5 levels, about 20 features. SVD decay, energy, stable and numerical rank. PCA baseline (proposal also commits to a Mahalanobis-style score).
- C. Injections on identical windows: isolated spikes, short liquidity withdrawal, persistent/coherent failure case. Vary magnitude, sparsity, duration, depth.
- D. 2x2 comparison: PCA/RPCA x uniform/top-of-book weights `[5,4,3,2,1]/15`, fixed before evaluation.
- E. Optional only after A–D: randomized SVD inside PCP, reusing the homework `randomizedSVD`.

Randomized SVD: standalone benchmark only (done); not integrated into PCP.

Approved Nov 29: one added experiment, scattered versus contiguous support (256 matched signed errors, 128x40, seeds 12/23/34, ranks 2/5/10, magnitudes 2/8; credit Arhaan Nisar). No other new experiments or algorithms.

Approved by Arav (Nov 26):
- Features per level `[askDistance,logAskSize,bidDistance,logBidSize]`, except level-1 `bidDistance` (identical to `askDistance`, both half spread) is replaced by top-level imbalance. 20 columns.
- Use the row 2-norm for primary cross-method comparisons and Mahalanobis's whitened row norm. Compare the uniform score `sum_j (1/5)*norm(level j)` with weights `[5,4,3,2,1]/15` within each method.
- PCA subtracts each window's column mean; RPCA gets the calibration-standardized `M`. Include a Mahalanobis-style PCA score.
- No detection delay (retrospective method sees future events); say why.

Data split (set in Milestone 2 before viewing spectra, approved by Arav): calibration 10:00–10:30; evaluation windows of 300 events starting 11:00, 12:00, 13:00, 14:00, 15:00.
PCA rank `k = 11` (median calibration-window k95); never retune on evaluation results. Primary comparison: window-fitted PCA vs window-fitted RPCA; calibration-fitted PCA is supplementary. Keep clean windows and corrupted copies separate; repeat injections across windows and seeds.
Injections (approved): standardized spikes +-2/4/8 on 1 or 2 features at about 2% of rows; liquidity withdrawal on raw sizes (50%/90%, 3 or 10 events) with features rebuilt and normalized by calibration statistics. precision@K uses K = number of injected rows (evaluation metric, not an alert threshold); report average precision with prevalence. Lambda multipliers 0.5/1/2 are all reported, never selected from results. Non-injected rows are not proven anomaly-free. Added in Milestone 4 (approved): levels 1/3/5 for both families, and a no-decomposition control baseline. Keep negative findings; never tune to favor RPCA or select the best lambda; use "average precision" and "precision@K" distinctly; windows/seeds from one day are not independent. Dense S on real data is a finding, not a bug.

- Proposal also lists qualitative case studies of natural high-score intervals. Tensor, DMD, online, deep learning: discussion or stretch only.

## Course alignment (textbook start pages)
Ch1 norms/projection (6); Ch2 SVD, norms (16); Ch3 Eckart–Young, energy, stable/numerical rank (30, 36); Ch4 least squares, conditioning (41); Ch5 PCA, Thm 5.5.1 (54, 60); Ch6 filtering (67); Ch12 randomized SVD (138); Ch14 §14.3 nuclear norm, Thm 14.3.1, §14.4 incoherence (180).
PCP/IALM is **not** in the textbook. Cite Candès, Li, Ma, Wright (2011, arXiv 0912.3599) and Lin, Chen, Ma (2010, arXiv 1009.5055); verify bibliographic details before use.

## Defaults (change only with approval; log in PROJECT_PROGRESS.md)
`lam = 1/sqrt(max(M.shape))`, `mu = 1.25/norm(M,2)`, `rho = 1.05` (changed from 1.5 on Nov 26 because 1.5 stopped early; approved by Arav), `muMax = mu*1e7`, `maxIter = 500`, `tol = 1e-6` (relative primal residual), initial `S = 0`, `Y = 0`, `rng = np.random.default_rng(352)`, trial `windowSize = 300`.

## Coding style (Arav's HW6)
- Jupyter notebook, NumPy first, Matplotlib. `##` headings, `####` subsections, short `#### Discussion` (2–3 sentences, computed results only).
- camelCase, short math names: `M,L,S,Y,U,s,VT,V,k,lam,mu,XCentered,relativeError,energyFraction,cumulativeEnergy,windowSize,eventScores,lambdaValues,filterFactors,LTrue,STrue,relativeErrors,exactTimes,randomTimes`.
- Compact: `U,s,VT = np.linalg.svd(M,full_matrices=False)`. No PEP 8 reformatting.
- `#Computing ...` / `#Building ...` / `#Plotting ...` comments, no space after `#`.
- Imports once at first use. Preallocated arrays, ordinary loops, intermediate variables, printed settings and checks, guards like `max(norm,1e-15)`.
- Functions only for repeated math. No classes, frameworks, config systems, helper sprawl, or library RPCA. Plain `assert` tests.

## Numerical rules
- Execute everything; never fabricate or hand-type results. Report nonconvergence and failures.
- `M` is `T x d`: rows chronological events, columns named features grouped by level. `L`, `S` same shape. Labels index evaluation rows.
- LOBSTER: book row `i` matches message row `i`; order `askPrice,askSize,bidPrice,bidSize` per level; prices are scaled by 10000 (verify on official page); remove dummy prices before statistics; raw sizes stay nonnegative.
- Calibration precedes evaluation. Fit normalization, PCA rank, and weights without evaluation labels. Handle zero variance and zero matrices.
- Every method gets identical data and injections. Fixed documented seeds.
- Report average precision and precision@K with prevalence and expected random AP matched to the window and positive count. Prevalence is constant-score AP and expected random precision@K. Report two 3-event withdrawals and one 10-event withdrawal separately. Do not double count events across overlapping windows.
- Do not tune until a favorable result appears; explain poor results.

## Team and Git
- Inspect partner code before adding functionality. Do not rewrite, reformat, overwrite, or claim it. Keep shared signatures stable.
- Official group repository: `https://github.com/anisar05/COE352-FinalProject.git` (public), local folder `../COE352-FinalProject`, integration branch `integration/group6-final`. The earlier repository `aravp4/COE352_FinalProject_Group6` is preserved and not edited. Do not push or merge into remote `main` without Arav's authorization.
- Arhaan Nisar's prototype is in commit `6c53471`; keep its credit and never merge its simulator results with AAPL results.
- Commit or push only after Arav reviews and approves. No push, force-push, merge, rebase, branch deletion, history rewrite, or discarding changes without approval.
- Commits use Arav's verified repo-local `aravp4` identity. Never change global Git config. **No AI co-author trailers, no AI attribution lines in commits or PRs, no AI collaborators.**
- Course AI policy: students must understand, verify, and explain all work. Add an AI-use acknowledgment only where the course requires it (the syllabus AI policy text asks for understanding and verification, not a disclosure statement; check Canvas before report submission), and keep it truthful and separate from Git metadata.
- Never commit course materials, raw data, credentials, or environment files.

## Handoff
Work one milestone at a time: state the math objective and textbook section, write the smallest code, run it, record results. Update `PROJECT_PROGRESS.md` after each milestone and before stopping (at about 85–90% of usage allowance). No unnecessary subagents.
