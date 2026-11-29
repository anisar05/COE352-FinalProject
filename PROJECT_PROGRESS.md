# PROJECT_PROGRESS.md

Last updated November 29, 2026

## Group repository integration (November 29, 2026): current state
This section supersedes the older state sections below, which describe the earlier repository.

- Repository `anisar05/COE352-FinalProject` (public). Local branch `integration/group6-final`; local `main` and remote `main` remain at `6c53471`. **Nothing pushed.**
- History: merge of `6c53471` with the nine verified commits through `dd978ab`, followed by integration commits (`git log --graph`).
- Added experiment (notebook, "Support Layout"): `layoutResults`, `figures/supportLayout.png`. 36 solves, all within residual tolerance, max gap 8.54e-3. Mean L error 0.0175 scattered vs 0.0754 block; S error 0.0255 vs 0.1067; block worse 18/18; L error by rank 2/5/10: block 0.0029, 0.097-0.102, 0.124; scattered ~1e-6, ~1e-6, 0.053; recall >=0.997 (group means), precision 0.780 vs 0.654.
- Verification: full notebook executed in a new virtual environment with the pinned README packages (49 code cells, no errors); data checksums match. Earlier numeric outputs agreed to floating-point round-off (about 1e-10 relative) apart from timings; figure files rendered differently in that environment, so the verified figures were not replaced. In the committed notebook, earlier cell outputs are those of the verified `3618929` run, the four support-layout cells carry outputs from the fresh run, execution counts were renumbered, and a repeated pandas import was removed.
- Report: 6 body pages with tables, references start page 7, 11 pt and 1 in margins; full PDF 11 pages with figures.
- Presentation: 15 main slides (13:40 planned, not rehearsed), backup divider, 13 backups.
- Open: Krushna Dash's and other contribution statements; Canvas checks; speaker confirmation; rehearsal; publication approval. The history to be published contains Arav's university email in commit metadata and `PROJECT_PROGRESS.md`.

## Project and repository state

**Robust PCA for Limit Order Book Anomaly Detection** is the COE 352 Group 6 project for Prof. Tan Bui-Thanh. Team members are Arav Patel, Krushna Dash, and Arhaan Nisar. The question is when principal component pursuit (PCP) separates controlled order-book anomalies better than PCA, and when its low-rank plus sparse model breaks down.

The computational implementation is complete, independently verified, and **frozen**. The approved final computational commit is `3618929eea1fa01d1e8e9767806e0de87b0f98bd` (*Refine experimental comparisons and verify numerical results*). Local `main`, its upstream `origin/main`, and GitHub `main` were verified at that commit. The [GitHub repository](https://github.com/aravp4/COE352_FinalProject_Group6) is private. The frozen computational history consists of eight commits. All eight use Arav Patel <aravp4@utexas.edu> as author and committer. The tracked history was checked for raw data, course references, temporary files, credential patterns, and automated co-author trailers.

The final archive is [COE352_FinalProject_Report_Materials.zip](../COE352_FinalProject_Report_Materials.zip) in the parent **COE 352 Final Project** folder. Its 22 files match the approved commit, including the executed notebook, README, progress notes as of that commit, all 17 figures, and both CSVs. Use this live file as the current handoff. Confirm Krushna and Arhaan can access the private repository or arrange access with Arav's approval. Local Git identity is verified. GitHub account verification of the commit email remains unconfirmed.

| Milestone | Completed work | Commit |
|---|---|---|
| 0 | Repository setup and data source notes | `9d9ecd5` |
| 1 | NumPy PCP and synthetic validation | `0cc1f00` |
| 2 | Objective certificates, LOBSTER features, and spectra | `219a638` |
| 3 | Clean-window PCA, Mahalanobis, and PCP | `6c8234a` |
| 4 | Spikes, withdrawals, weighting, and lambda sensitivity | `90cf67c` |
| 5 | Coherent blocks, window-size study, and natural cases | `261f080` |
| 6 | Standalone randomized SVD benchmark and consolidation | `905b1b2` |
| 7 | Independent audit, reporting corrections, fresh execution, and final figures | `3618929` |

## Independent audit and approved corrections

- **PCP.** Verified the nuclear-norm plus entrywise L1 objective under `L + S = M`, singular value soft thresholding at `1/mu`, entrywise soft thresholding at `lambda/mu`, the L-then-S update, multiplier update, and capped penalty schedule. The default penalty is `lambda = 1/sqrt(max(M.shape))`, with `rho = 1.05` and relative reconstruction residual tolerance `1e-6`. The solver and its parameters were retained. Status now means **met reconstruction residual tolerance**. A feasible primal objective and feasible dual lower bound measure objective accuracy separately. The new diagonal example makes the distinction concrete.
- **Data and split.** Both local LOBSTER input checksums matched. All 301,586 checkable message-to-book transitions agreed for the 301,587 AAPL rows. Repeated timestamps stayed in file order and no rows were removed. Verified the factor of 10,000 for stored prices and the 20 features across five levels. These use distances from the midpoint in basis points and `log1p` sizes, with top-level imbalance replacing the duplicate bid distance. The 10:00–10:30 calibration interval supplies normalization statistics and calibration model fits. Five nonoverlapping evaluation windows start at 11:00 through 15:00 on the hour. No calibration/evaluation leakage was found, including in the 600-event sensitivity runs.
- **PCA and Mahalanobis.** Verified window centering, best rank-k reconstruction, and projection using the calibration PCA basis. The primary PCA rank is now derived from the rounded median centered 95%-energy rank of the calibration windows. It remains 11. The covariance-solve check reproduced calibration-ridged Mahalanobis distances. The primary comparison uses each method's row 2-norm after its own transformation, including Mahalanobis's whitened row norm. The paired uniform-versus-weighted comparison stays within each method.
- **Injections.** Each method received the same corrupted input within an experiment. The primary study used five 300-event windows and three paired seeds per setting, yielding 270 spike and 180 withdrawal cases. Selected levels were 1, 3, and 5. Spikes perturb one or two standardized features at magnitudes 2, 4, or 8 and mark six rows. Withdrawals reduce displayed sizes by 50% or 90% and rebuild the features with the fixed calibration statistics. All 180 withdrawal row masks matched the changed rows. The two 3-event intervals and single 10-event interval are summarized separately. Coherent and random-sign blocks share support and magnitude in the size features.
- **Scoring.** Average precision (AP) is the precision-weighted sum of recall increments across score thresholds. Precision@K measures precision among the top K rows, where K is the number of injected rows. Verified score grouping for AP and random tie ordering at the precision@K cutoff with 1,215 exhaustive small ranking cases. Prevalence is constant-score AP and expected random precision@K. Expected random AP is higher for these finite windows and is computed separately using the matching window length and K. Paired clean AP uses the same labels on the unmodified window.
- **Randomized SVD and reproducibility.** Verified the Chapter 12 Gaussian sketch, QR, projected SVD, and rank truncation. The final fresh run used checksum-verified inputs in a temporary directory and executed all 46 code cells in 227 seconds with zero errors. It generated 17 PNGs and two CSVs. Seven unaffected PNGs matched the prior checkpoint byte for byte. Unaffected reported metrics and the benchmark's non-timing columns matched. The first corrected replay exposed a lambda-table indexing error. The reporting cell was fixed before the successful fresh run.
- **Reporting and environment.** Clarified the window-size and fixed-lambda interpretation, corrected the statement of Theorem 5.5.1, recorded exact dependencies, and generated `spikeDetection.png`, `withdrawalDetection.png`, and `coherentDetection.png` as standalone panels. [README.md](README.md) contains the pinned setup. The tested kernel was Anaconda `python3` on macOS with Python 3.12.2, NumPy 1.26.4, Pandas 2.2.2, Matplotlib 3.9.2, threadpoolctl 3.5.0, Jupyter 1.0.0, nbconvert 7.16.4, ipykernel 6.28.0, IPython 8.27.0, and matplotlib-inline 0.1.6.

**Superseded reporting.** The old mixed comparison gave standard RPCA uniform-score spike AP of about 0.20/0.83/1.00 at magnitudes 2/4/8 alongside Mahalanobis row AP. Use the row results below. Replace “Mahalanobis best or tied in 8 of 11” with **8 of 13** after splitting withdrawal designs. Replace pooled withdrawal prevalence 0.027 with the design-specific prevalence and chance AP below. Earlier counts of “converged” runs establish residual tolerance only. Drop claims that window length has an isolated causal effect.

## Final verified results

### Recovery, spectra, and clean windows

- **Synthetic recovery.** The 200×30 rank-2 case with 2% sparse corruption recovered L and S with relative errors **4.93e-7** and **3.58e-7** in 21 iterations. Support precision and recall were both 1. In the 36-run sweep, median L error was about 1e-6 at rank 2, 2.3e-4 to 6.4e-2 at rank 5, and 0.0535 to 0.191 at rank 10. In all 22 cases with L error above 1e-3, a feasible split had a lower PCP objective than the known true split. The 30% corruption and rank-20 controls gave L errors of 0.130 and 0.467. These are empirical recovery limits, distinct from feasibility and optimization accuracy.
- **Residual and objective accuracy.** All **3,090** anomaly-study PCP solves met the relative reconstruction residual tolerance. The largest relative duality gap was **0.3833%**. For `diag(1,0)`, the residual reaches zero in two iterations, with feasible objective 0.8660 and certified optimum 0.7071, a relative gap of **18.35%**. On the five clean windows, default gaps were 3.2e-4 to 9.0e-4. Reducing `rho` to 1.01 brought these below 1e-4, changed S by at most 0.213%, and preserved all top-15 lists.
- **Real-data spectrum.** Centered evaluation windows require **9–12 of 20 modes** for 95% energy and have stable rank **3.0–4.9**. The shuffled reference requires 16–18 modes and has stable rank 6.5–11.6. All centered windows have numerical rank 20 using a cutoff of 1% of the leading singular value. The 98 calibration subwindows give a median 95%-energy rank of **11**. Those 11 modes retain 87.0% of the energy of the full calibration matrix. Separate window and full-calibration energy statements in the report.
- **Clean-window decompositions.** Window PCA relative residuals are 0.15–0.24 and calibration PCA residuals are 0.30–0.40. At standard lambda, PCP recovers L of rank **10–11**, and **65–71%** of entries of S exceed 1e-3 in absolute value. Every row has a nonzero sparse score at that cutoff. Dense S persists in the tighter solves. On these windows, sparsity is a weak model for ordinary book variation.

### Detection and sensitivity

Median **row-score AP**, pooling feature counts and tested depths within each spike magnitude:

| Spike magnitude | No decomposition | Window PCA | Calibration PCA | Mahalanobis | RPCA 0.5× | RPCA 1× | RPCA 2× |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 0.121 | 0.708 | 0.315 | **0.807** | 0.121 | 0.353 | 0.717 |
| 4 | 0.807 | 0.774 | 0.854 | **1.000** | 0.852 | **1.000** | **1.000** |
| 8 | **1.000** | 0.560 | **1.000** | **1.000** | **1.000** | **1.000** | **1.000** |

Window PCA's residual retains 0.47 of magnitude-2 spikes and 0.09 of magnitude-8 spikes on the injected entries. Standard RPCA retains at least 0.95. This explains the large-spike failure of window-fitted PCA in this experiment. Mahalanobis is highest or tied in **8 of 13** descriptive summary settings. Its exceptions are all four withdrawal settings and magnitude-2 level-5 spikes, where RPCA 2× scores 0.686 versus 0.654 for Mahalanobis.

| Withdrawal design | Prevalence | Expected random AP | Best median AP, 50% cut | Best median AP, 90% cut |
|---|---:|---:|---|---|
| Two 3-event intervals | 0.0200 | 0.0373 | 0.0419 (window PCA) | 0.0719 (RPCA 0.5×) |
| One 10-event interval | 0.0333 | 0.0504 | 0.0556 (window PCA) | 0.0831 (RPCA 1×) |

Some 90% cuts raised AP above chance and paired clean scores. **Median precision@K was zero in all 28 primary withdrawal cut-by-design-by-method comparisons.** The median feature change per injected row was 0.54 and 1.75 standardized units for 50% and 90% cuts, respectively. At a 90% cut, standard RPCA AP is 0.0586 for the short intervals and 0.0831 for the long interval, while Mahalanobis AP is 0.0611 and 0.0444.

- **Depth weighting.** For standard RPCA, top-of-book weighting changes mean spike AP by **+0.076, −0.102, and −0.477** at levels 1, 3, and 5 compared with uniform weighting. The no-decomposition control also benefits at level 1 and loses performance at level 5. This is a trade-off in the scoring rule.
- **Lambda.** Across the prespecified 0.5×/1×/2× values, median L rank goes **1/11/20** and median S density goes **0.943/0.692/0.065**. Pooled spike row AP is 0.852/1.000/1.000. At 2×, L is full rank. A higher penalty can improve spike ranking while degrading the intended decomposition or a different anomaly family. The notebook reports all three settings.
- **Coherent versus random signs.** A magnitude-4 coherent block shifts ten size features together and has rank one. At durations 20/50/100, standard RPCA AP goes **1.00/0.74/0.59** and the retained change in S falls from about 0.74 to 0.14. With matched random signs, AP is 1.00 and S retains about 0.96 of the change. The no-decomposition control and Mahalanobis score 1.00 on all three coherent durations. This supports the identifiability explanation that some changes fit both the low-rank and sparse descriptions.
- **Window size.** At 150/300/600 events, calibration PCA ranks are **10/11/12**. Coherent-block AP is **0.22/0.74/0.55** with standard lambda and **1.00/0.74/0.33** with lambda held at `1/sqrt(300)`. The penalties coincide at 300. Within-size contrasts show lambda sensitivity. Across sizes, book observations, injection locations, and positive counts also change. At 2% prevalence the matched random AP is **0.0502/0.0373/0.0298**. Magnitude-2 spike Mahalanobis AP is 0.92/0.85/0.84. In this sensitivity study, withdrawal median AP stays at or below 0.09 and median precision@K at or below 0.08.
- **Natural events.** The Mahalanobis example is a three-share bid that narrowed the spread from $0.17 to $0.01 and was executed on the next message. The RPCA example has a one-share best ask and a $0.06 spread against a $0.11 window median. The window PCA peak occurs just after 306 shares executed at the best ask within 3 ms and the spread widened from $0.05 to $0.14. Use these unlabeled intervals as descriptive examples of unusual statistical patterns.
- **Randomized SVD.** One BLAS thread, 200 timings, 50 error sketches, oversampling 5, and no power iterations. At target ranks **5/10/15**, the benchmark CSV gives speedups of **1.65–1.89× / 1.14–1.21× / 0.85–0.88×**. Use the CSV for timing ranges. The notebook prose lists 1.22× for the rank-10 maximum, which is 1.21494× in the CSV. Median approximation errors were 9–13% and 9–24% above the optimal rank-k truncation for ranks 5 and 10, and matched at 15 when the sketch spanned all 20 features. Exact SVT stays in PCP because it has to retain every singular value above the iteration threshold. These timings are specific to the tested matrices and machine.

**Limits on interpretation.** The study uses one AAPL trading day. Windows and seeds are dependent, and the 13 settings are descriptive comparisons. Controlled standardized-feature and size edits do not simulate exchange behavior. Recovery depends on the arrangement of the disturbance as well as its size and support. Window-fitted methods use the whole window, so the study provides retrospective rankings and no online detection delay.

## Figure and table index

The strongest figures for the team's empirical contributions are **spikeDetection**, **coherentDetection**, **weightingByLevel**, and **withdrawalDetection**. Use **singularSpectrum** to establish the real-data setting and **summaryTable** for exact report numbers. Artifact paths are relative to the repository.

| File | Evidence and supported conclusion | Best use |
|---|---|---|
| [syntheticRecovery.png](figures/syntheticRecovery.png) | Known rank-2 L and sparse S are nearly recovered in the easy case. | Main report |
| [penaltyGrowth.png](figures/penaltyGrowth.png) | Penalty growth changes the accuracy and runtime trade-off. | Backup |
| [syntheticSweep.png](figures/syntheticSweep.png) | Recovery degrades with rank and corruption in the tested sweep. | Main report |
| [tradingDay.png](figures/tradingDay.png) | Intraday context and the chronological calibration/evaluation split. | Backup |
| [singularSpectrum.png](figures/singularSpectrum.png) | Centered spectra and energy versus shuffling show moderate structure. | Report and presentation |
| [cleanDecomposition.png](figures/cleanDecomposition.png) | Visual comparison of M, L, S, and PCA residual. S is dense on a clean window. | Main report |
| [detectionMagnitude.png](figures/detectionMagnitude.png) | Full row-score comparison with matched chance lines for spikes and both withdrawal designs. | Main report |
| [spikeDetection.png](figures/spikeDetection.png) | Small-spike Mahalanobis lead and large-spike window-PCA absorption. | Main presentation |
| [withdrawalDetection.png](figures/withdrawalDetection.png) | Cut and interval design affect AP, with consistently weak withdrawal ranking. | Report and presentation |
| [weightingByLevel.png](figures/weightingByLevel.png) | Paired AP gains at the top of book come with losses at deeper levels. | Report and presentation |
| [lambdaSensitivity.png](figures/lambdaSensitivity.png) | Rank and density move in opposite directions, and AP depends on anomaly type. | Main report |
| [coherentBlock.png](figures/coherentBlock.png) | Full magnitude/duration comparison of detection and retained disturbance. | Main report |
| [coherentDetection.png](figures/coherentDetection.png) | Matched magnitude-4 contrast isolates the effect of sign coherence in this design. | Main presentation |
| [windowSize.png](figures/windowSize.png) | Standard and fixed-lambda curves show sensitivity within sizes. | Backup |
| [naturalEvents.png](figures/naturalEvents.png) | Three unlabeled high-score book intervals with economic context. | Backup |
| [factorSummary.png](figures/factorSummary.png) | Dense overview of detection and decomposition sensitivity across factors. | Backup |
| [randomizedSVD.png](figures/randomizedSVD.png) | Approximation error versus speed on the tested matrices. | Backup |
| [summaryTable.csv](figures/summaryTable.csv) | Thirteen settings each for AP and precision@K, with prevalence and matched random AP. | Main report source table |
| [randomizedSVDTable.csv](figures/randomizedSVDTable.csv) | Eighteen matrix/rank benchmark rows with timings and errors. | Backup source table |

## Course requirements and presentation guidance

- **Confirmed course materials.** The report is limited to six pages excluding figures and references. Group 6 presents December 7 for at most 15 minutes, with all three members speaking. The rubric weights problem and significance 10%, state of the art 20%, group contributions 50%, and results and interpretation 20%. Include future work. The announcement weights the project grade 90% presentation and 10% report and states submission at 4 p.m. on the last class day.
- **Canvas to verify.** Confirm the exact due date, current submission instructions, and any acknowledgment requirement. The syllabus policy reviewed November 26 requires students to understand, verify, and explain their work. No disclosure statement was identified there. Follow any applicable course acknowledgment requirement. The team's internal target remains Sunday night, November 29.
- **Proposal alignment.** Present the work as a reproduction of PCP and an empirical application to limit order books. The contributions are the controlled comparisons, measured breakdowns of separation and scoring, and a reproducible analysis. Cover related approaches briefly in the state of the art. Explain why the final study uses AP and precision@K, provides retrospective scores, and benchmarks randomized SVD separately. Natural cases are qualitative. Potential extensions belong in future work.
- **Mathematical level.** Use Chapter 2 for SVD and norms, Chapter 3 for Eckart–Young, retained energy and ranks, Chapter 5 for centered PCA and covariance, Chapter 12 for the randomized range finder, and Chapter 14 for nuclear-norm shrinkage and the related incoherence discussion. Theorem 5.5.1 gives a spectral error bound of `2 ||N||₂` for arbitrary additive noise when the target rank is at least the rank of the true signal. A large sparse spike can have a large spectral norm.
- **Explanations the team should be able to give.** Mahalanobis measures a row after scaling its covariance directions. PCP minimizes a low-rank penalty plus a sparse penalty. IALM alternates thresholding and a multiplier update to enforce reconstruction. The duality gap compares a feasible objective with a certified lower bound. AP describes a ranking across all score thresholds. Identifiability asks whether the same observed matrix supports distinguishable low-rank and sparse explanations. Cite the original papers for PCP and IALM and use the course notes for the supporting linear algebra. [Candès et al.](https://doi.org/10.1145/1970392.1970395) · [Lin, Chen, and Ma](https://arxiv.org/abs/1009.5055)

## Next task for Claude Code

1. Read [AGENTS.md](AGENTS.md) and this handoff, then inspect the [executed notebook](COE352_Final_Project.ipynb) and the selected figures and CSVs at the final commit.
2. Review `../COE 352 Proposal (1).pdf` and `../352FinalProject_announcement.png`. Use `../352Final_Project_Teams_and_Proposals.md` for the six-page limit and confirm current Canvas details with Arav.
3. Propose a report structure, presentation narrative, figure selection, and three-speaker division for Arav's approval. Build around the small-spike comparison, coherent-block failure, weak withdrawal detection, and depth-weighting trade-off.
4. Wait for approval before drafting. Keep the notebook, algorithms, datasets, experiments, figures, and final numerical results frozen. Any documentation commit, push, or collaborator invitation requires Arav's authorization.

## Report and presentation drafts (November 28, 2026)

Arav approved the outline, thesis, priorities, and the coherent-block derivation. Computation stays frozen at `3618929`. Drafts are uncommitted and must not be committed or pushed without approval.

- `report/COE352_Group6_Report.tex` (figures read from `../figures/`), `report/pagecheck.tex` (no figures, for the six-page limit), `report/REQUIREMENTS_CHECKLIST.md`. Compiled with Tectonic (conda env `coe352tex`); 6 body pages without figures. Review ZIP: `../COE352_Report_and_Presentation_Drafts.zip`.
- `slides/COE352_Group6_Presentation.pptx` (editable, 15 main slides, 13:35 planned, 12 backups, speaker notes) and `..._preview.pdf` (PowerPoint export).
- Individual contributions pending confirmation by all members; speakers tentative.
- Next: Arav review, team contributions, Canvas checks.

## Final report and presentation review (November 28, 2026)

Arav approved the audit corrections. The revised report has six body pages including all four tables, four figure pages, and one bibliography page. The revised deck has 15 main slides, one untimed divider, and 12 backup slides. Its LibreOffice PDF export and all 28 synchronized speaker notes were checked. The 13:35 budget and three speaking assignments are tentative.

The numerical tables match the frozen computation, and the notebook, figures, and raw input checksums are unchanged. The final-review ZIP is `../COE352_Report_and_Presentation_Final_Review.zip`. Arav approved this package for commit and push to private `main` for group review.

### Remaining submission tasks

- [ ] Confirm individual contributions with all three members before filling the report placeholder.
- [ ] Confirm the exact Canvas deadline, submission formats, page-count instructions, and any applicable academic acknowledgment.
- [ ] Confirm speaking assignments with the group.
- [ ] Complete mathematical preparation so each member can explain their sections and answer questions about assumptions, metrics, and limitations.
- [ ] Conduct a timed group rehearsal with handovers, slide changes, and figure explanations.
- [ ] Make any final submission-specific corrections after group and Canvas review.
