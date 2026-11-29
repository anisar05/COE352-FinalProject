# Speaker notes (speakers and times are tentative)

## Slide 1: When Does Robust PCA Help?

[Tentative speaker: Krushna | 0:20]
Hi, we're Group 6. We asked a simple question: when does robust PCA actually help find unusual events in a limit order book? We'll go through the problem, prior work, what we did, and what we found.

## Slide 2: Unusual order book events need ranking without labels

[Tentative speaker: Krushna | 1:00]
A limit order book lists waiting buy and sell orders at each price. Here, Apple's best bid is 585.33 for 18 shares and its best ask is 585.94 for 200.
Orders, cancellations, and trades can change the displayed book. If the best quotes thin out, the same order can move the price farther. Real events rarely come with labels, so we test how well each score ranks known disturbances.
A high score marks an unusual observation for review.

## Slide 3: Prior work: separating low-rank and sparse parts

[Tentative speaker: Krushna | 1:15]
Principal component analysis keeps the best rank-k fit in the spectral and Frobenius norms. Large spikes can pull the fitted directions.
Robust Principal Component Analysis, or RPCA, is a family of methods. We use Principal Component Pursuit, or PCP. Candès and coauthors penalize the singular values of L and the absolute entries of S. Exact recovery needs their incoherence, random support, and rank and sparsity bounds. A disturbance that is both low rank and sparse is hard to assign.
We reproduce Lin's inexact augmented Lagrange multiplier method. The faster non-convex methods have their own recovery assumptions.

## Slide 4: Prior work: variants and order book methods

[Tentative speaker: Krushna | 0:45]
Stable PCP changes the noise assumption. Outlier Pursuit changes the corruption from entries to whole columns. Online and tensor methods change how the data arrive or how they are arranged.
DeepLOB forecasts price direction with labels. Letteri studies outlier scores through a trading backtest.
We use original PCP on complete windows so we can compare the rankings and study where known disturbances go in the split.

## Slide 5: From order book to the matrix M

[Tentative speaker: Krushna | 1:00]
We use Apple's five-level LOBSTER sample, with 301,587 rows. All 301,586 checkable message-to-book transitions agree. Hidden executions can leave the displayed book unchanged.
Each row is one event. We use each price's distance from the midpoint and the log of one plus each displayed size. At level 1 both distances equal half the relative spread, so one becomes the top-level size imbalance. That gives 20 features.
The green block sets all feature scales. We use five later windows of 300 events. Arav will explain how we compare the methods.

## Slide 6: What we contributed

[Tentative speaker: Arav | 0:30]
We reproduced PCP and IALM in NumPy and checked feasibility and the objective gap separately. Our experiments use matched injections and test depth weights, the penalty, window length, and coherent blocks. Slide 10 shows the solver check. Slides 13 and 14 show the cost calculation and the detection trade-offs.

## Slide 7: Three descriptions of normal behavior

[Tentative speaker: Arav | 1:05]
For PCA, the score is the length of what its top 11 directions cannot reconstruct. We fit the directions on either the test window or the calibration data. The rank comes from the median number of modes needed for 95 percent energy on calibration windows.
For Mahalanobis, project on calibration directions, divide each coordinate by the square root of its variance plus the ridge, and take the row norm. A move in a quiet direction counts more.
For PCP, the score is the row norm of S. We also score the centered input directly.
We inject feature spikes, cut displayed sizes, or shift size features together. Every method scores the same perturbed rows. Average precision summarizes the ranking. Precision at K is the injected fraction of the top K, with K equal to the number of injected rows.

## Slide 8: Solving PCP: shrink, shrink, correct

[Tentative speaker: Arav | 0:55]
Take an SVD and subtract one over mu from the singular values, clipping at zero, to obtain L. For S, subtract lambda over mu from each magnitude, clip at zero, and restore the sign.
Add mu times the reconstruction residual to Y, then increase mu up to its cap. The residual test checks reconstruction. It leaves objective accuracy to the gap check.
At rank 10 our randomized SVD benchmark was only slightly faster and was less accurate, so we retained exact SVD.

## Slide 9: Validation: recovery works, within limits

[Tentative speaker: Arav | 1:10]
We start with synthetic matrices where we know the planted split. On the left is the median L error: tiny at rank 2, about 5 to 19 percent at rank 10. In 22 of 36 trials a feasible split has a lower objective than the planted one, so even an exact solve would miss it.
On the right is a matched test, from Arhaan's experiment, adapted to our solver. Same low-rank matrix, the same 256 errors with the same signs and sizes. Only their positions change: scattered, or packed into one 16 by 16 block.
Packing them raises the mean L error from 1.8 to 7.5 percent, and the block is worse in all 18 pairs. The block puts 16 of 40 entries of a row in error, far from the random positions the theory assumes.
This is about where errors sit. Later we keep the positions and change the signs.

## Slide 10: A small residual does not mean optimal

[Tentative speaker: Arav | 1:00]
The residual checks reconstruction. The duality gap checks the objective for the feasible pair L and M minus L. D is a lower bound on the optimum, and P is our feasible objective. P minus D, divided by P, bounds the relative objective error.
With rho equal to 1.5, the residual test passed while the gap reached 7.6 percent. Our two-by-two example has zero residual and an 18.35 percent gap.
Across 3,090 anomaly solves, the largest gap was 0.383 percent. Arhaan will now show what the model does on actual book windows.

## Slide 11: Real windows: moderately low rank, dense S

[Tentative speaker: Arhaan | 0:50]
The left plot shows that 9 to 12 of 20 modes give 95 percent of the centered energy. Independently shuffled columns need 16 to 18. Those windows have numerical rank 20 at one percent of the leading singular value.
The right panel shows S for one clean window. Across windows 65 to 71 percent of entries have magnitude above 0.001, and every row has such an entry. Recovered L has rank 10 to 11 at a cutoff of one millionth of its largest singular value.
A tighter solve changed S by at most 0.21 percent and preserved the top-15 lists. The dense result persisted.

## Slide 12: Spikes: Mahalanobis leads at magnitude 2

[Tentative speaker: Arhaan | 1:10]
Here are the median results for six spike rows out of 300. The dotted line is the expected AP of a random ranking, about 0.037.
At magnitude 2, Mahalanobis scores 0.81, window PCA 0.71, and standard PCP 0.35. PCP beats window PCA at magnitudes 4 and 8, where it ties Mahalanobis at 1.00.
At magnitude 8, window PCA leaves about 9 percent of the change on the injected entries. The no-decomposition control already ranks those spikes perfectly.
Mahalanobis is highest or tied in 8 of 13 descriptive settings.

## Slide 13: Longer coherent blocks rank worse under standard PCP

[Tentative speaker: Arhaan | 1:00]
We shift ten size features together. At standard lambda, median AP falls from 1.00 to 0.74 to 0.59 as the coherent shift grows from 20 to 50 to 100 rows. The matched random-sign blocks stay at 1.00.
For the isolated rank-one block, the cost in L is the magnitude times the square root of the product of the duration and feature count. The cost in S is lambda times the magnitude times that product. With ten features and lambda equal to one over root 300, they tie at 30 rows.
On slide 9 we moved the errors; here the positions are fixed and only the signs change. The shorter coherent blocks rank better here. The 30-row calculation compares isolated assignments; the full matrix includes the background.

## Slide 14: Withdrawals stay hard; depth weights trade off

[Tentative speaker: Arhaan | 0:55]
For withdrawals we tried two three-event intervals or one ten-event interval. Some 90 percent cuts lift average precision above matched chance, but median precision at K is zero in all 28 primary comparisons. The strongest median AP is 0.083.
On the right, median depth results pool spike sizes at the standard penalty. The signed numbers underneath are mean paired AP changes from uniform weighting. Weighting helps at level 1 and hurts deeper levels. The plain row norm already ties the top-weighted median at level 1.

## Slide 15: Conclusions and future work

[Tentative speaker: Arhaan | 0:45]
PCP recovered the easy synthetic split. On our book windows, S stayed dense even under a tighter solve. Mahalanobis led or tied across the three pooled spike magnitudes, and standard PCP ranked the longer coherent blocks worse than the shorter one.
For future work, try stable PCP for dense ordinary variation and size-change features for withdrawals. Our results rank past events. An alert system needs past-only fitting and a threshold set in advance. Arhaan built a prototype of that on simulated data; testing it on real days is next. Thank you.

## Slide 16: Backup slides

Backup slides for questions. They are outside the timed talk.

## Slide 17: IALM: why each update is right

Fix S and Y. The augmented Lagrangian as a function of L is the nuclear norm of L plus mu over 2 times the squared distance from L to M minus S plus Y over mu, plus a constant. Theorem 14.3.1 gives the minimizer: singular value thresholding at 1 over mu. The S step is the same idea entry by entry: soft thresholding at lambda over mu.
Convergence: Lin, Chen and Ma prove it for nondecreasing mu with a divergent sum of 1 over mu, and show it can fail when the sum is finite. Our cap makes mu bounded eventually, but the residual test stops us long before the cap, so we verify with the duality gap.

## Slide 18: Duality gap: why D is a lower bound

The inner product of Y with L is at most the spectral norm of Y times the nuclear norm of L. For S, the corresponding bound uses the largest absolute entry of Y and the entrywise one norm of S. These two bounds give a lower bound on every feasible objective. We scale Y until both limits hold.
For the diagonal example, Y equal to lambda M is feasible. Its lower bound equals the objective of the all-sparse split, which certifies that optimum.

## Slide 19: Average precision, precision@K, and random ranking

Example with four events where events 1 and 3 are injected and the scores are 4, 3, 2, 1. At the first threshold precision is 1 and recall one half. At the third, precision is two thirds and recall one. Average precision is one half times 1 plus one half times two thirds, which is 0.833. Precision at K equals 2 is one half.
For random ranking with distinct scores, the expected average precision is larger than the prevalence in a finite window, which is why we report the matched value.

## Slide 20: Mahalanobis distance and covariance regularization

The centered calibration matrix gives the covariance directions, with variances equal to squared singular values over N minus 1. Divide each squared coordinate by its variance plus the ridge, sum, and take the square root. The ridge limits the weight on directions with very small variance. The condition number is about 133 here, and the measured change in scores is tiny.

## Slide 21: Identifiability: the isolated coherent block

For the isolated block, if lambda times root tau c is at least one, take Y equal to minus a b transpose over root tau c. Its spectral norm is one and its largest absolute entry is at most lambda. Its dual value matches the all-L objective.
If lambda times root tau c is at most one, take Y equal to minus lambda a b transpose. This gives the all-S objective. At equality both pure assignments and their mixtures are optimal for the isolated block. The order-book background affects the actual split.

## Slide 22: Parameter sensitivity: λ

All three lambda values were fixed in advance. Doubling lambda improves small-spike AP and gives full-rank L in this study, while coherent-block AP is only 0.17, 0.25, and 0.38. Halving lambda lowers the cost of S. Coherent-block AP is 1.00 and median L rank is one, but the longest block retains about 0.65 of its change in S. No single setting is selected from these labels.

## Slide 23: Parameter sensitivity: window length

Window lengths of 150, 300 and 600 events start at the same times. The calibration rule gives ranks 10, 11 and 12. Standard lambda depends on length, so we also held it fixed. Longer windows also contain different data and more injected rows, so we cannot isolate the effect of length.

## Slide 24: Parameter sensitivity: penalty growth ρ

With faster penalty growth the residual test passes in fewer iterations, with larger gaps. The figure compares the gap and L error. At rank 10 the L error stays near six percent even with the tighter optimization, consistent with model mismatch in this case.

## Slide 25: Randomized SVD benchmark

Randomized SVD draws a Gaussian matrix, forms a sketch, takes a reduced QR, and does a small SVD. With oversampling 5 and rank 15 the sketch already has all 20 columns, so nothing is saved. Chapter 12 expects an advantage when the target rank is much smaller than both dimensions, which is not true here.
Separately, Arhaan put randomized SVD inside the whole PCP solver on simulated books. It was slower than exact PCP at 10, 30, and 50 levels, with some convergence failures at 10. We kept the exact solver.

## Slide 26: Data checks, leakage, and fairness

All checkable message-to-book transitions match, including hidden executions that leave the displayed book unchanged. Calibration supplies the feature scales, PCA rank, calibration PCA fit, and Mahalanobis covariance. The calibration fits stay fixed while all methods score the same corrupted rows. Window PCA and PCP refit on each evaluation window, so their scores are retrospective. Source: LOBSTER, the Limit Order Book System at Humboldt Universität zu Berlin, and Huang and Polak's reconstruction report (2011).

## Slide 27: Natural high-score events (unlabeled)

These are three unlabeled illustrations of what the scores pick up. A high score marks an unusual observation under that particular score.

## Slide 28: Changes from the proposal

We changed a few items from the proposal and we say why. Average precision and precision at K suit rare injected rows. Detection delay needs a method that only uses past data, and ours uses the whole window.

## Slide 29: From rankings to alerts: a simulated prototype

Arhaan built a separate monitoring prototype. It answers a different question: when should we raise an alert? It uses only a trailing window, sets each threshold on untouched validation data, and counts events detected and the delay for those it detects. It runs on a simulated order book, so we do not compare its numbers with our Apple results.
