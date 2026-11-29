# PROJECT_PROGRESS.md
Last updated: Nov 28, 2026

## Git state
- Root: `COE352_FinalProject_Group6/` inside the reference folder. Branch `main`; remote private and empty (nothing pushed).
- Local identity: `Arav Patel <aravp4@utexas.edu>`; confirm the address is verified on the GitHub account (not checkable with current token scopes).
- Auth verified: `gh` logged in as `aravp4`; repo-local helper `!gh auth git-credential`; Git resolves username `aravp4`. System helper `osxkeychain` runs first and currently also returns `aravp4`. `gh` lives in `/opt/anaconda3/bin`. Global config unchanged.
- Only collaborator is `aravp4`; teammates not added; no teammate code exists in the repo.
- Pre-review computational checkpoint: `905b1b2`, "Add randomized SVD benchmark and consolidate results". Arav approved the verified final corrections on Nov 28.
- Earlier local commits (approved, not pushed): `9d9ecd5` "Set up project and document data sources", `0cc1f00` "Implement and validate robust PCA", `219a638` "Add order book feature preprocessing and spectrum analysis", `6c8234a` "Compare PCA, Mahalanobis, and RPCA scores on clean windows", `90cf67c` "Evaluate injected anomalies, weighted scoring, and lambda sensitivity", `261f080` "Add persistent-shift, window-size, and natural-event studies".

## Stage
**Computational implementation and independent review are complete. The verified results are final.** Report and slide drafting are separate.

## Milestones
| # | Content | Commit |
|---|---|---|
| 0 | Setup, shared files | `9d9ecd5` |
| 1 | PCP and synthetic validation | `0cc1f00` |
| 2 | Duality gap, LOBSTER data, features, spectra | `219a638` |
| 3 | PCA, Mahalanobis, PCP on clean windows | `6c8234a` |
| 4 | Spikes, withdrawals, weighting, lambda | `90cf67c` |
| 5 | Coherent block, window size, natural events, summary | `261f080` |
| 6 | Randomized SVD benchmark, figures, consolidation | `905b1b2` |

## Completed
Context review (announcement, teams file, proposal, master brief sections, HW6 code cells, relevant textbook pages, syllabus AI policy), milestones 0 to 6 above. The notebook is the source of truth; edit it directly (the scripts that first generated it are not in the repository).

## Signatures
`softThreshold(X,tau)`, `singularThreshold(X,tau)`, `runRPCA(M,lam=None,mu=None,rho=1.05,maxIter=500,tol=1e-6)` returns `L,S,errors,Y` (Y added for the gap); `pcpObjective(L,S,lam)`; `dualityGap(M,L,Y,lam)` returns `gap,primal,dual`; `buildFeatures(book)`; `rankMeasures(A)` returns `s,cumulativeEnergy,k90,k95,k99,stableRank,numericalRank`; `buildSynthetic(T,d,r,p,spikeSize,rng)` returns `LTrue,STrue`.

## Milestone 1 results (seed 352, T=200, d=30, spikes +-5, unit-std LTrue)
- Easy case r=2, p=0.02: 21 iterations, L error 4.93e-7, S error 3.58e-7, rank 2, support precision/recall 1.
- rho study (r=5, p=0.005): L error 3.55e-2 (rho 1.5), 9.08e-3 (1.2), 2.30e-3 (1.05), 1.61e-3 (1.01). r=10: rank 17 at rho 1.5, 10 at 1.05.
- Sweep, 3 trials, median L error: r=2 about 1e-6 (one 5% trial 8.98e-3); r=5 2.3e-4 to 6.4e-2; r=10 5.3e-2 to 0.19. All met reconstruction residual tolerance.
- All 22 of 36 trials with L error above 1e-3 had negative objective gap: PCP at this lambda prefers a pair other than the truth.
- Controls: p=0 gives S=0; p=0.30 L error 0.130; r=20 L error 0.467.
- Recall is 1 but support precision is low at high rank (threshold 1e-3 on S).

- Duality gap (rho 1.5 / 1.05 / 1.01): 1.4e-2..7.6e-2 / 2.2e-4..5.2e-3 / 3.0e-5..3.7e-4. rho 1.05 costs about 4-6x the time of 1.5. Largest sweep gap 6.1e-3.

## Milestone 2 results (AAPL 2012-06-21, 5 levels)
- 301587 x 6 messages, 301587 x 20 book; no missing/dummy/crossed/misordered rows, no halts, 0 rows removed; 301586/301586 book changes match messages. 14194 repeated time stamps (file order kept).
- Calibration 29698 events, no zero-variance features. Eval window column means up to 0.69..1.52 calibration std (non-stationarity); windows last 20..40 s; max |z| 2.95.
- Centered windows: k95 9..12, stable rank 3.0..4.9, numerical rank (0.01*s1) 20. Shuffled reference: k95 16..18, stable rank 6.5..11.6.
- Calibration (98 windows) centered k95: median 11, range 6..13.

## Milestone 3 results (clean windows, no labels)
- Variables: `cleanWindows`, `windowResiduals`, `calibrationResiduals`, `mahalanobisScores`, `LWindows`, `SWindows`, `cleanRowScores`. `eventScores(R)` returns `uniformScore,weightedScore,rowScore`.
- Relative residual: window PCA 0.15..0.24, calibration PCA 0.30..0.40 (k=11 keeps 87.0% calibration energy).
- Mahalanobis: condition 133, delta=1e-6*lambda1 effect <=2.7e-5, mean d^2 20.0 calibration, 12.4..22.3 evaluation.
- PCP (rho 1.05): 136..162 iterations, gap 3.2e-4..9.0e-4, rank 10..11, density |S|>1e-3 65..71%, |S|>0.1 42..53%, all rows, ||S||/||M|| 0.37..0.62, about 0.05..0.07 s.
- rho 1.01: gap <1e-4, S change <=0.21%, identical top 15. The tighter runs still return dense S.
- Method agreement uses row scores for all four methods. Across different methods, mean top-15 overlap ranges from 1.0 to 4.4 (random overlap 0.75) and mean rank correlation from −0.066 to 0.405. The weighting analysis keeps the within-method uniform/weighted overlap.

## Milestone 4 results (450 corrupted copies, 5 windows x 3 seeds, one trading day)
- Signatures: `injectSpikes(M,magnitude,numFeatures,level,rng)` returns `MCorrupt,featureMask`; `injectWithdrawal(windowBook,cutFraction,duration,level,rng)` returns `MCorrupt,bookCorrupt,rowMask`; `rankingMetrics(score,rowMask)` returns `AP,precisionK` (tie-aware; matches scikit-learn AP to 1e-16 on 2000 tied cases); `scoreMethods(M)` returns `allScores,diagnostics,residuals`. Tables: `experiments`, `results`, `pcpResults`, `keptResults`.
- Seeds: `default_rng([352,window,seed,0])` spikes, `[352,window,seed,1,duration]` withdrawals.
- Runtime 67 s; 1350 PCP runs all met reconstruction residual tolerance. Max relative duality gap 1.5e-3.
- Prevalence 0.020 (K=6) or 0.0333 (K=10). This is constant-score AP and expected random precision@K. Matched expected random AP is 0.0373 or 0.0504.
- Spikes, median row-score AP at magnitudes 2/4/8: no decomposition 0.121/0.807/1.000, window PCA 0.708/0.774/0.560, calibration PCA 0.315/0.854/1.000, RPCA 0.5x 0.121/0.852/1.000, RPCA 1x 0.353/1.000/1.000, RPCA 2x 0.717/1.000/1.000, Mahalanobis 0.807/1.000/1.000.
- Withdrawals are split by 50%/90% cut and by interval design. The best median AP over methods at 50% is 0.0419 for two 3-event intervals and 0.0556 for one 10-event interval. At 90% the maxima are 0.0719 and 0.0831. All 28 cut-by-design-by-method medians are zero for precision@K. Some 90% cases show AP lift over both the matched random reference and the paired clean ranking. Median standardized row change is 0.54/1.75 for 50%/90% cuts.
- Window PCA absorbs spikes (surviving fraction 0.47 at size 2, 0.09 at size 8); RPCA 1x keeps >=0.95.
- Weighted minus uniform (RPCA 1x, spikes, mean AP): L1 +0.076, L3 -0.102, L5 -0.477; same pattern without decomposition (+0.150, L5 -0.365).
- Lambda .5x/1x/2x: median rank 1/11/20, density .94/.69/.065, pooled spike row-score AP 0.852/1.000/1.000. At 2x L is full rank (not a low-rank separation). None selected.

## Milestone 5 results (medians over 5 windows x 3 seeds, one day, not independent)
- Signatures: `injectBlock(M,magnitude,duration,pattern,start,rng)` (duration <=100) returns `MCorrupt,featureMask`; `scoreMethods(M,rank=pcaRank,baseLam=1/sqrt(windowSize),multipliers)` returns `allScores,diagnostics,residuals`; injection functions gained optional `numRows`, `numIntervals` (defaults unchanged; M4 outputs verified identical); `addSummary(factor,setting,table,intervalDesign)`. Tables: `blockResults`, `blockDiagnostics`, `sizeResults`, `sizeDiagnostics`, `summary`, `chosen`.
- Seeds: `[352,window,seed,2..3]` blocks, `[352,window,seed,4..6,T]` window study.
- Coherent block (10 size features), size 4, duration 20/50/100 (prevalence .067/.167/.333), row-norm AP: RPCA 1x 1.00/0.74/0.59; 2x 0.17/0.25/0.38; window PCA <=0.29; none, calibration PCA, Mahalanobis, RPCA .5x 1.00. Share left in S (1x) .74/.18/.14; random-sign control .96 and AP 1.00; median rank 11.
- Window size 150/300/600: calibration ranks 10/11/12. Coherent (1/6 of window) RPCA standard lambda .22/.74/.55 (rank 11); fixed 1/sqrt(300) 1.00/.74/.33 (rank 4/11/20). Spike 2: Mahalanobis .92/.85/.84; window PCA .81/.82/.78; calibration .48/.53/.71; RPCA std .50/.44/.37; none .44/.27/.14. Withdrawals <=.09. Expected random AP for 3/6/12 spike or withdrawal rows: 0.0502/0.0373/0.0298. At 300 events standard and fixed lambda coincide. The two curves show lambda sensitivity at each fixed size. Across sizes the observations, injection locations, and positive counts also change.
- Natural events (clean peaks): window 3 row 161680 (3-share bid, spread .17 to .01, executed next message); window 5 row 234722 (1-share best ask, spread .06 vs median .11); window 2 row 126640 (306 shares at best ask executed in 3 ms, spread .05 to .14). No claim of intent.
- Mahalanobis has the highest or tied unrounded median AP in 8 of 13 descriptive summary settings. The other settings are the four cut-by-design withdrawal settings and level-5 magnitude-2 spikes.
- Runtime about 25 s blocks, 73 s window study; All runs met reconstruction residual tolerance. Max relative duality gap 3.8e-3. Full notebook about 4 minutes.

## Limitations
One ticker and day; correlated windows; feature-space injections are not exchange simulations; block pattern is a single fixed sign pattern on size features; window study confounds length with effective lambda, content, and positive count; no labels for natural events.

## Randomized SVD benchmark (p=5, q=0, 1 thread, 200 timed runs, 50 sketches)
- `randomizedSVD(A,k,p,rng)` returns `U,s,VT`; table `benchmarkResults`, saved to `figures/randomizedSVDTable.csv`.
- Windows 300x20 and calibration 29698x20. Fresh speedups for k=5/10/15 were 1.65–1.89 / 1.14–1.22 / 0.85–0.88. Median errors were 9–13% and 9–24% above exact at k=5 and 10, and matched exact at k=15. Timings vary by run and machine.
- Not integrated into PCP (PCP rank 10..11; thresholding needs all values above 1/mu). Power iterations not tested.


## Independent review and verification
- The independent replay of `905b1b2` and checks supported the underlying PCP implementation and frozen experiments. Corrected the headline row-score comparisons, withdrawal design pooling, random AP references, and solver status labels.
- The diagonal example `diag(1,0)` reaches zero residual in two iterations but returns a feasible objective of 0.8660 against a certified optimum of 0.7071, a relative gap of 18.35%. The tested studies had much tighter certificates. The residual-only stopping rule gives no objective-accuracy guarantee on arbitrary inputs.
- Verified the PCP and IALM papers and textbook references, including Theorem 5.5.1 (the spectral-norm perturbation bound holds for arbitrary additive noise), Theorem 14.3.1 (SVT), and §§12.3 and 12.6 (randomized SVD). Cite Candès et al. for PCP identifiability and §14.4 for related incoherence.
- Fresh `nbconvert` replay in a temporary directory with both checksum-verified inputs completed in 227 s. All 46 code cells ran in order with zero errors. The run generated 17 PNGs and two CSVs.
- Seven unaffected figures match the prior checkpoint byte for byte. Unaffected synthetic, alignment, decomposition, weighting, persistent-block and window-size numerical outputs match. Randomized SVD non-timing columns also match. The regenerated timings are stored with the fresh outputs.
- All 3,090 PCP runs in the three anomaly studies met reconstruction residual tolerance. The largest relative duality gap was 0.00383277 (0.3833%). The 26 summary rows and matched withdrawal medians were checked against the independent replay.
- No absolute input paths or additional notebook dependencies. The primary PCA rank is derived from the calibration median and remains 11.

## Report materials (`figures/`)
- Method and validation: syntheticRecovery, penaltyGrowth, syntheticSweep
- Data and low-rank structure: tradingDay, singularSpectrum, cleanDecomposition
- Standalone detection panels: `spikeDetection.png`, `withdrawalDetection.png`, `coherentDetection.png`.
- Supporting comparisons: `detectionMagnitude.png`, `weightingByLevel.png`, `coherentBlock.png`, `windowSize.png`, `lambdaSensitivity.png`, `factorSummary.png`.
- `summaryTable.csv` has 13 row-score AP settings and 13 precision@K settings with prevalence and matched expected random AP.
- Interpretation: naturalEvents. Extension: randomizedSVD, randomizedSVDTable.csv


## Checks carried forward
Use row scores in cross-method comparisons and paired uniform/weighted scores for depth weighting. Keep the two withdrawal designs separate. Compare AP against the matching random-rank expectation. Report residual tolerance and relative duality gap separately. Natural cases are unlabeled and the window-size study is descriptive.

## Commands
`jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.kernel_name=python3 --ExecutePreprocessor.timeout=1500 COE352_Final_Project.ipynb` (about 5 minutes)

## Environment
Notebook kernel (Anaconda `python3`): Python 3.12.2, NumPy 1.26.4, Pandas 2.2.2, Matplotlib 3.9.2, threadpoolctl 3.5.0, Jupyter 1.0.0, nbconvert 7.16.4, ipykernel 6.28.0, IPython 8.27.0, matplotlib-inline 0.1.6.

## Plan and acceptance tests
1. Repo setup. Done: identity and auth checked; no teammate code yet.
2. PCP + synthetic. Done, passed. Pass: `softThreshold([-3,0,2],1)=[-2,0,1]`; `SVT(diag(3,1),1)=diag(2,0)`; `M=0` returns zeros; on T=200,d=30,r=2,p=0.02 residual below tol within maxIter, target L error below 1e-3; controls `STrue=0` and dense S reported.
3. LOBSTER + features. Done, passed. Pass: equal row counts, 4D=20 raw and 6 message columns, no dummies, bid<ask, finite `T x d`, calibration before evaluation, spectrum/energy/stable rank on 3+ windows.
4. PCA baselines. Done, passed. Pass: `||M-Mk||_F` equals tail singular-value norm and never increases with k.
5. Injections A, B. Done, passed. Pass: labels length T, unlabeled rows unchanged, sizes nonnegative, same arrays for all methods.
6. 2x2 comparison. Done. Pass: AP=1 on a perfect hand ranking; AP, precision@K, prevalence, 3+ seeds.
7. Failure case C, lambda and window sensitivity, natural case study, clean full execution. Done.
8. Randomized SVD benchmark. Done.

## Decisions
Approved Nov 26 (details in `AGENTS.md`): imbalance replaces level-1 bid distance; row score for primary comparisons and within-method uniform versus weighted scores; PCA window centering; `Y=0`; Mahalanobis score; no detection delay.

## Open issues and limitations
- One stock and one day; windows and seeds are correlated; no significance claims.
- Injections are feature-space or size edits, not exchange simulations; block experiment uses one fixed sign pattern on size features.
- Window study confounds length with effective lambda, window content, and positive count.
- PCP S is dense on real data at the default lambda; larger lambda gives full-rank L.
- Withdrawal ranking remains weak. Primary-study median precision@K is zero, and some 90% cuts show AP lift.
- d=20 is skinny; recovery theory is weak and randomized SVD has little to gain.
- No detection delay (retrospective). Natural events are unlabeled.
- HW5 notebook not available; `randomizedSVD` follows textbook 12.3 and the knowledge base, not verified against Arav's HW5 code.
- Confirm `aravp4@utexas.edu` is verified on GitHub before pushing; collaborators to be added.
- Confirm report due date on Canvas; Group 6 presents Dec 7.
- Syllabus AI policy (checked Nov 26) requires students to understand, verify, and explain submitted work. Check Canvas for any acknowledgment requirement before report submission.
- LOBSTER data and course materials are not redistributed in the repository.
- Several decisions logged above were added during execution; team should be able to explain them.

## Exact next task
Report and slide drafting follow separately using the verified notebook and figures. Push requires separate authorization.
