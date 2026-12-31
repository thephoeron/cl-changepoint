# CL-CHANGEPOINT build plan

This is the implementation plan for [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

The maintainer approved the pitch on 2026-12-31, with every pick listed under
"Decisions" in the pitch. No code exists yet. Each milestone waits for the
maintainer's approval before it starts, and each version comes as one pull
request. M1 to M5 make up v0.1; M6 to M8 are the roadmap after it, and M9 is
the full code review at its end. The novelty survey is done; see
[SURVEY.md](SURVEY.md).

Every feature's tests use [cl-falsify](https://github.com/thephoeron/cl-falsify):
every exported symbol tested, branch coverage measured on SBCL with sb-cover,
and generated signals drawn from [CL-ISAAC](https://github.com/thephoeron/cl-isaac)
seeds, so that every trial replays on any implementation. Floating-point
results are compared by tolerance. Tests read CR LF and LF alike.

## Order

| Milestone | Waits for |
|---|---|
| M1, first costs and exact search | [cl-time-series](https://github.com/thephoeron/cl-time-series) 0.1.0 to finish (the costs and searches can start on plain prefix sums before then) |
| M2, more costs | M1 |
| M3, approximate searches and evaluation | M1 |
| M4, benchmark and documentation | M2, M3 |
| M5, release v0.1.0 | M4 |
| M6, v0.2 | M5 |
| M7, v0.3 | M6 |
| M8, v0.4 | M7 |
| M9, full code review | M8 |

## M1. First costs and exact search

Version 0.0.1.

### F1.1 System and package

- Create the ASDF system `cl-changepoint`, its package, and the test system on cl-falsify.
- Set up CI on GitHub Actions for SBCL, CCL, ECL, ABCL, Clasp, CLISP and CMUCL, with only SBCL required, and every result shown in the README.
- Add the MIT licence header and docstring conventions to every source file.

### F1.2 Reading a time series

- Read a cl-time-series series into compensated (Neumaier) prefix sums of double floats, one set for each cost that has them; coerce rationals and integers here.
- Read encodings other than columns a block at a time, once.
- Map results back to positions and, through the series' index, to times.

### F1.3 Weights and missing values

- Carry row weights into the sufficient statistics (Σw, Σwx, Σwx²), and allow change points only at run boundaries.
- Signal an error on a missing value by default; with `:skip`, give the row weight zero and never start a segment on it.
- Skip a multivariate row whole when any dimension is missing.

### F1.4 First costs

- The `segment-cost` generic function and its precomputation step, with costs as CLOS classes that users can extend.
- L2 (mean shift), weighted.
- Normal (mean and variance), univariate and weighted, with the variance floor (relative to the series' noise estimate, with an absolute fallback, settable by the caller).
- L1 (median shift), unweighted, signalling an error on weighted data.

### F1.5 Exact search and penalties

- Optimal partitioning.
- PELT, with minimum segment length counted in total weight, each cost's own minimum, and the jump option.
- Fixed penalties (BIC/SIC, MBIC, AIC, Hannan–Quinn, manual), with total weight as n.

### F1.6 Results

- Segment objects with start, end, cost and fitted parameters.
- Change point positions and times as the search's values.

### F1.7 Linear algebra, in this repository

- Covariance, and Cholesky with log-determinant, for the Normal costs.
- Document that these routines move to the EigenLisp standard libraries once they offer linear algebra.

### F1.8 Tests

- PELT and optimal partitioning give identical segmentations on generated signals.
- Each cost agrees with a naive recomputation from the raw segment.
- Large shifts in generated piecewise signals are found exactly.
- Every encoding of the same data gives the same segmentation.
- Run-length input matches the data written out point by point when that search is limited to run boundaries.
- Skipping missing values matches leaving those rows out, mapped back to the original positions and times.
- Degenerate segments: a constant stretch and a single row of weight k give finite costs, and the Normal cost of a constant segment equals its value at the floor.

## M2. More costs, with the spacing rules

Version 0.0.2.

### F2.1 Multivariate Normal

- Multivariate Normal cost with covariance and log-determinant, the floor added to the diagonal, weighted.

### F2.2 Count and binary costs

- Poisson with exposure from the time index (bin durations; the step on a regular index; one unit on an ordinal index), weighted, with 0·log 0 = 0 and an error on negative counts.
- Bernoulli, weighted, with 0·log 0 = 0 and an error on values other than 0 and 1.

### F2.3 Exponential cost

- Exponential cost on waiting times, with the floor on the mean waiting time and an error on negative values.
- A function that turns event timestamps into waiting times.

### F2.4 Trend and autoregressive costs

- Linear regression on the actual times (positions on an ordinal index), with least squares by QR in this repository.
- Autoregressive AR(p) costs, accepting regular and ordinal indexes, signalling an error on an irregular one, and leaving out rows whose value or lags fall in a gap.
- Each cost declares its minimum number of distinct times, and both use the variance floor.

### F2.5 Nonparametric costs

- Rank-based cost.
- Kernel costs (RBF, linear, cosine) on a Gram matrix.

### F2.6 Tests

- Naive-recomputation tests for every new cost.
- All-zero Poisson and Bernoulli segments cost zero; all-zero waiting times hit the exponential floor.
- A Poisson segment's rate matches counts over durations.
- Autoregressive costs signal an error on an irregular index.
- No cost returns an infinity or a NaN on generated data with constant stretches.

## M3. Approximate searches and evaluation

Version 0.0.3.

### F3.1 Searches

- Segment neighbourhood (dynamic programming) for a known number of change points.
- Binary segmentation, with a test that k change points are returned when k are asked for.
- Bottom-up merging.
- Sliding-window search, with widths counted in points.

### F3.2 Evaluation metrics

- Precision, recall and F1 with a margin.
- Annotation cover, Hausdorff distance and Rand index.

### F3.3 Turing Change Point Dataset reader

- An optional system, `cl-changepoint/tcpd`, that reads the dataset's JSON series and annotations through shasht, from a pinned commit fetched at test time, never copied into this repository.

## M4. Benchmark and documentation

Version 0.0.4.

### F4.1 Benchmark

- A Lisp benchmark in this repository that generates piecewise-constant and piecewise-linear signals in ruptures' documented shapes (lengths 10³, 10⁴, 10⁵; dimensions 1 and 5) from fixed seeds, and times PELT (L2, Normal, RBF), binary segmentation and dynamic programming.
- The reference figures of ruptures and of R's changepoint package beside ours, with links to their sources and prose instructions for measuring them; no Python, R or C in this repository.
- Accuracy on the Turing Change Point Dataset beside the published F1 and cover figures of van den Burg and Williams.

### F4.2 Documentation

- Docstrings on every definition, checked for correctness.
- README with the results of each Lisp in CI, the benchmark and the accuracy table.
- A manual page for costs, searches, penalties and the spacing rules.

### F4.3 Coverage

- Full branch coverage on SBCL with sb-cover, with each test shown able to fail by breaking the library on purpose.

## M5. Release v0.1.0

### F5.1 Release

- CHANGELOG for every version up to 0.1.0.
- Quicklisp and Ultralisp submission notes for the maintainer, who makes the release tag.

## M6. Version 0.2

### F6.1 E-Divisive

- E-Divisive with a permutation test for each split, seeded by CL-ISAAC so the answer is the same on every implementation.

### F6.2 Wild binary segmentation

- Wild binary segmentation, after its published reference is checked.

### F6.3 CROPS

- Every optimal segmentation over a penalty interval, with an elbow helper.

## M7. Version 0.3

### F7.1 CUSUM

- CUSUM and Page–Hinkley-style detectors for mean shifts, with per-observation allowance and threshold.

### F7.2 Bayesian online change point detection

- Conjugate models: Normal with unknown mean and variance, Poisson–Gamma, Beta–Bernoulli.
- Hazards per step and per unit of time, and user hazard functions that get the run length and the gap.
- Run-length pruning and a streaming interface: feed one observation, read the run-length distribution and the most likely change point.
- A test that the run-length distribution sums to one.

## M8. Version 0.4

### F8.1 Benchmark regressions

- Read a benchmark history (commit, value) and report the commits where a change point falls, for CI use.

## M9. Full code review

### F9.1 Review

- Review the whole library at the end of the roadmap, before the last release, for anything missed along the way.

## After the roadmap

These come later and aren't milestones yet: weights for the L1, rank and
kernel costs; per-dimension missing values in multivariate data; moving the
linear algebra to the EigenLisp standard libraries.
