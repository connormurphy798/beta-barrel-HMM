# 0001. HMM is implemented from scratch in numpy

- **Status:** Accepted
- **Date:** 16Dec2026

## Context

Training here is supervised. Every residue in a training structure carries a topology
label derived from the structure itself, so parameter estimation is a counting problem
over known state paths rather than an inference problem over hidden ones.

`hmmlearn`, the obvious library choice, is built for the opposite case. Its `fit()` is
Baum-Welch over unlabeled observation sequences; there is no API for fitting to
(observation, state path) pairs. Training it on labeled data means computing the
transition and emission counts externally and assigning them to `startprob_`,
`transmat_` and `emissionprob_` by hand, at which point the library is supplying
decoding and nothing else.

Secondarily, this is a solo portfolio project whose purpose is work that can be
explained and defended in full, and the inference algorithms are the part that
demonstrates competence rather than incidental machinery around the science.

## Decision

Forward/backward, Viterbi, posterior decoding and parameter estimation are written by
hand in numpy, in `src/tmbhmm/hmm.py` and `model.py`. No `hmmlearn`, `pomegranate` or
equivalent is used for inference.

The decision covers inference, not the test suite. A library may be used in `tests/` as
a reference oracle (see [Consequences](#consequences)); checking an implementation against an
independent one is not the same as delegating to it.

## Alternatives considered

- **`hmmlearn`.** Rejected on the fit described above: its training API is
  unsupervised, and the work left over after routing around that is most of the work.
- **`pomegranate` v0.x.** API is a close match for what this project needs: states are
  built explicitly, each wrapping a distribution; transitions are added one at a time,
  so a transition never declared cannot acquire probability during training; and
  `fit(sequences, labels=..., algorithm='labeled')` performs supervised estimation by
  counting transitions between labeled states and fitting each state's distribution
  from the observations assigned to it, with pseudocount support and a semi-supervised
  mode for partially labeled sequences. Rejected on the secondary ground instead: it
  would do the part of the project that is the point.

  Additionally, using `pomegranate` would be subject to three caveats. Labels name *states*,
  not topology classes, so an architecture with several hidden states per observable label
  (as the HMM implemented here will likely have) requires supplying the state path and amounts
  to label-constrained EM, which is code I'd have to write either way. Whether emission tying
  survives `fit` is version-dependent and was not established (see TODO 11). And v1.x is a PyTorch
  rewrite with a different HMM API, while v0.14 is Cython built against numpy 1.x. Since numpy 2.0
  broke ABI compatibility, v0.14 may not install into a numpy 2.x environment at all.
  <!-- The tying question and the v0.14 install both remain unverified. Check:
  `pip index versions pomegranate`, then try v0.14 in a throwaway env. -->
- **A library used for decoding only, with parameters estimated by hand.** Rejected:
  it keeps the dependency and the API constraints while leaving the estimation code to
  be written anyway.

## Consequences

- The scaling or log-space handling in forward/backward is the project's own problem.
  Underflow over sequences of several hundred residues is the expected failure mode and
  has to be handled deliberately.
- Correctness has to be established by the project's own tests rather than by trusting
  a maintained library. Forward/backward bugs are silent: a transposed index or a
  mis-specified backward pass still yields finite, plausible numbers, and would surface
  as unexplained accuracy loss rather than as a failure.
- To make that tractable, `hmmlearn` is used in `tests/` as a reference oracle. With
  identical parameters set by hand on both sides and no fitting on either, the project's
  forward log-likelihood, Viterbi path and posterior marginals are checked against
  `score`, `decode` and `predict_proba`. This covers arbitrary-length sequences, where
  hand-computed cases stop being feasible past about length three.
  - The oracle validates the engine, not the model: it reaches only the parts `hmmlearn`
    also implements, and cannot check the architecture constraints, any tying, the
    estimation code, or label-constrained training. Hand-verified small cases are still
    required for those.
  - `hmmlearn` therefore becomes a test-only dependency, belonging in `environment.yml`
    (as opposed to `pyproject.toml`) ([0003](0003-environment-split.md)).
    - That dependency is not free: `hmmlearn` requires scikit-learn, which pulls in scipy. A
      fairly heavy chain enters the development environment for something used only in tests,
      and it has to solve on both WSL and the cluster. Accepted because silent
      forward/backward bugs are the costliest failure mode available here.
- The state architecture, including any tied emissions or constrained transitions, is
  unconstrained by what a library's API happens to express.
- Estimation from fully labeled paths is cheap to write (counts and normalization)
  so the real implementation cost sits in decoding and in the numerical care above.
  <!-- This holds only while every hidden state is determined by its label. If the
  architecture ends up with several states per observable label (periodic strand
  states, say), training becomes label-constrained EM and the cost goes back up.
  Revisit when the state architecture is settled. -->

## Revisit if

Not revisited. The decision defines what the project is.
