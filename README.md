# CL-CHANGEPOINT

A planned portable library of change point detection for Common Lisp: it
finds the moments when a time series changes its behaviour, such as a shift
in its mean, its variance, its trend or its distribution, offline over a
whole series and online as observations arrive.

**Status: pitch only. No code yet.** The pitch is the starting point for
building the library later with Claude Code.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  feasibility trials, portability approach, assumptions, decisions and the
  sources checked so far.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## What v0.1 is to do

- **Exact segmentation** by optimal partitioning and PELT, with penalties
  (BIC, MBIC, AIC, Hannan–Quinn or your own).
- **Approximate searches:** binary segmentation, bottom-up merging and
  sliding windows, and segment neighbourhood for a known number of changes.
- **Segment costs** for mean, mean and variance, median, counts, binary
  data, waiting times, linear trends, autoregressive models, ranks and
  kernels, each with stated rules for uneven spacing and for degenerate
  segments.
- **Evaluation** against annotated change points, including the Turing
  Change Point Dataset.

It reads its input through
[cl-time-series](https://github.com/thephoeron/cl-time-series), so run
lengths, weights and missing values carry through to the searches.
E-Divisive and CROPS are planned for v0.2, online detection (CUSUM and
Bayesian online change point detection) for v0.3, and a helper that finds
the commit where a benchmark regressed for v0.4.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> chose to pursue
the idea, approved the pitch and its decisions, and orchestrates and
maintains the project.

## License

MIT. See [LICENSE](LICENSE).
