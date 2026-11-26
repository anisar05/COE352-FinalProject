# PROJECT_PROGRESS.md
Last updated: Nov 26, 2026

## Git state
- Root: `COE352_FinalProject_Group6/` inside the reference folder. Branch `main`; remote private and empty (nothing pushed).
- Local identity: `Arav Patel <aravp4@utexas.edu>`; confirm the address is verified on the GitHub account (not checkable with current token scopes).
- Auth verified: `gh` logged in as `aravp4`; repo-local helper `!gh auth git-credential`; Git resolves username `aravp4`. System helper `osxkeychain` runs first and currently also returns `aravp4`. `gh` lives in `/opt/anaconda3/bin`. Global config unchanged.
- Only collaborator is `aravp4`; teammates not added; no teammate code exists in the repo.
- Local commits (approved, not pushed): `9d9ecd5` "Set up project and document data sources", `0cc1f00` "Implement and validate robust PCA", `219a638` "Add order book feature preprocessing and spectrum analysis".

## Stage
Milestones 1 to 3 approved and committed. Milestone 4 in progress (Nov 26). Push not approved.

## Completed
- Reviewed announcement, teams file, proposal, master brief (§1–13, 18–21), HW6 code cells (representative), textbook contents, p37, p60, p180; syllabus AI policy; knowledge-base headings and style notes.
- Drafted `AGENTS.md`, `CLAUDE.md`, `PROJECT_PROGRESS.md`, `README.md`, `.gitignore`. Moved into the repo on Nov 26; parent folder keeps short pointer `AGENTS.md` and `CLAUDE.md`.

## Signatures
`softThreshold(X,tau)`, `singularThreshold(X,tau)`, `runRPCA(M,lam=None,mu=None,rho=1.05,maxIter=500,tol=1e-6)` returns `L,S,errors,Y` (Y added for the gap); `pcpObjective(L,S,lam)`; `dualityGap(M,L,Y,lam)` returns `gap,primal,dual`; `buildFeatures(book)`; `rankMeasures(A)` returns `s,cumulativeEnergy,k90,k95,k99,stableRank,numericalRank`; `buildSynthetic(T,d,r,p,spikeSize,rng)` returns `LTrue,STrue`.

## Results (Nov 26, seed 352, T=200, d=30, spikes +-5, unit-std LTrue)
- Easy case r=2, p=0.02: 21 iterations, L error 4.93e-7, S error 3.58e-7, rank 2, support precision/recall 1.
- rho study (r=5, p=0.005): L error 3.55e-2 (rho 1.5), 9.08e-3 (1.2), 2.30e-3 (1.05), 1.61e-3 (1.01). r=10: rank 17 at rho 1.5, 10 at 1.05.
- Sweep, 3 trials, median L error: r=2 about 1e-6 (one 5% trial 8.98e-3); r=5 2.3e-4 to 6.4e-2; r=10 5.4e-2 to 0.19. All converged.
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
- Variables: `cleanWindows`, `windowResiduals`, `calibrationResiduals`, `mahalanobisScores`, `LWindows`, `SWindows`, `uniformScores`. `eventScores(R)` returns `uniformScore,weightedScore,rowScore`.
- Relative residual: window PCA 0.15..0.24, calibration PCA 0.30..0.40 (k=11 keeps 87.0% calibration energy).
- Mahalanobis: condition 133, delta=1e-6*lambda1 effect <=2.7e-5, mean d^2 20.0 calibration, 12.4..22.3 evaluation.
- PCP (rho 1.05): 136..162 iterations, gap 3.2e-4..9.0e-4, rank 10..11, density |S|>1e-3 65..71%, |S|>0.1 42..53%, all rows, ||S||/||M|| 0.37..0.62, about 0.05..0.07 s.
- rho 1.01: gap <1e-4, S change <=0.21%, identical top 15. Dense S is not an optimization artifact.
- Method agreement: top-15 overlap 0.6..3.8 (chance 0.75), rank correlation -0.07..0.40.

## Commands
`jupyter nbconvert --to notebook --execute --inplace COE352_Final_Project.ipynb`

## Environment
Anaconda Python 3.12.7, NumPy 1.26.4, Matplotlib 3.9.2; pandas, scikit-learn, threadpoolctl import.

## Plan and acceptance tests
1. Repo setup. Done: identity and auth checked; no teammate code yet.
2. PCP + synthetic. Done, passed (pending review). Pass: `softThreshold([-3,0,2],1)=[-2,0,1]`; `SVT(diag(3,1),1)=diag(2,0)`; `M=0` returns zeros; on T=200,d=30,r=2,p=0.02 residual below tol within maxIter, target L error below 1e-3; controls `STrue=0` and dense S reported.
3. LOBSTER + features. Done, passed (pending review). Pass: equal row counts, 4D=20 raw and 6 message columns, no dummies, bid<ask, finite `T x d`, calibration before evaluation, spectrum/energy/stable rank on 3+ windows.
4. PCA baselines. Done, passed (pending review). Pass: `||M-Mk||_F` equals tail singular-value norm and never increases with k.
5. Injections A, B (Nov 28). Pass: labels length T, unlabeled rows unchanged, sizes nonnegative, same arrays for all methods.
6. 2x2 comparison (Nov 28–29). Pass: AP=1 on a perfect hand ranking; AP, precision@K, prevalence, 3+ seeds.
7. Failure case C, lambda and window sensitivity, natural case study, Restart and Run All (Nov 29).
8. Optional randomized SVD only if 1–7 pass.

## Decisions
Approved Nov 26 (details in `AGENTS.md`): imbalance replaces level-1 bid distance; equal-weight uniform score plus row 2-norm; PCA window centering; `Y=0`; Mahalanobis score; no detection delay.

## Open issues
- Confirm `aravp4@utexas.edu` is verified on the GitHub account before pushing.
- Collaborators to be added by Arav after the first commit.
- HW5 notebook (`randomizedSVD`, style) not available.
- `d=20` is very skinny; PCP recovery theory gives weak guarantees there.
- Confirm report date on Canvas (Group 6 presents Dec 7).
- Injections of size `z` must be sized against evaluation |z| below 3.

## Exact next task
Milestone 4: injections A (isolated spikes in standardized features) and B (3..10 event liquidity withdrawal on raw top sizes, then `buildFeatures`) on copies of `cleanWindows`, with row labels, repeated over windows and seeds. Report average precision, precision@K, prevalence.
Pending approval: injection grid, and a predeclared lambda sensitivity (0.5x, 1x, 2x) reported for all values, not selected from labels.
