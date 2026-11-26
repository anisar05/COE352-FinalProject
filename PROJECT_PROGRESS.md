# PROJECT_PROGRESS.md
Last updated: Nov 26, 2026

## Git state
- Root: `COE352_FinalProject_Group6/` inside the reference folder. Branch `main`; remote private and empty (nothing pushed).
- Local identity: `Arav Patel <aravp4@utexas.edu>`; confirm the address is verified on the GitHub account (not checkable with current token scopes).
- Auth verified: `gh` logged in as `aravp4`; repo-local helper `!gh auth git-credential`; Git resolves username `aravp4`. System helper `osxkeychain` runs first and currently also returns `aravp4`. `gh` lives in `/opt/anaconda3/bin`. Global config unchanged.
- Only collaborator is `aravp4`; teammates not added; no teammate code exists in the repo.
- First commit "Set up project and document data sources" (local, approved, not pushed).

## Stage
Setup approved (Nov 26). Milestone 1 (PCP and synthetic validation) in progress. Push not approved.

## Completed
- Reviewed announcement, teams file, proposal, master brief (§1–13, 18–21), HW6 code cells (representative), textbook contents, p37, p60, p180; syllabus AI policy; knowledge-base headings and style notes.
- Drafted `AGENTS.md`, `CLAUDE.md`, `PROJECT_PROGRESS.md`, `README.md`, `.gitignore`. Moved into the repo on Nov 26; parent folder keeps short pointer `AGENTS.md` and `CLAUDE.md`.

## Signatures (proposed, not implemented)
`softThreshold(X,tau)`, `singularThreshold(X,tau)`, `runRPCA(M,lam,mu,maxIter,tol)` returning `L,S,errors`.

## Environment
Anaconda Python 3.12.7, NumPy 1.26.4, Matplotlib 3.9.2; pandas, scikit-learn, threadpoolctl import. No project commands or numerical results yet.

## Plan and acceptance tests
1. Repo setup. Done: identity and auth checked; no teammate code yet.
2. PCP + synthetic (Nov 26–27). Pass: `softThreshold([-3,0,2],1)=[-2,0,1]`; `SVT(diag(3,1),1)=diag(2,0)`; `M=0` returns zeros; on T=200,d=30,r=2,p=0.02 residual below tol within maxIter, target L error below 1e-3; controls `STrue=0` and dense S reported.
3. LOBSTER + features (Nov 27). Pass: equal row counts, 4D=20 raw and 6 message columns, no dummies, bid<ask, finite `T x d`, calibration before evaluation, spectrum/energy/stable rank on 3+ windows.
4. PCA baselines (Nov 28). Pass: `||M-Mk||_F` equals tail singular-value norm and never increases with k.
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
- LOBSTER sample not downloaded.

## Exact next task
On approval, milestone 1 in `COE352_Final_Project.ipynb`:
- `softThreshold`, `singularThreshold`, `runRPCA` with `Y=0` start; hand-checked asserts.
- Synthetic: T=200, d=30, r in {2,5,10}, p in {0.005,0.02,0.05,0.10}, 3 trials; `LTrue` scaled to unit std, `STrue` entries +-5 on random support (proposed).
- Controls: `STrue=0`, p=0.30, `M=0`.
- Report L and S errors, residual, iterations, rank of L, support precision/recall; heat maps and convergence plot.
