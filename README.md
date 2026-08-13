# Silicon Bench — Architecture Decision Explorer

An interactive, browser-based demo of a semiconductor **architecture decision
engine**: pick a device spec and watch a depth-first backtracking constraint
solver walk a configuration pipeline (init → read → write → unmap → media →
reliability → device config), qualifying each option, checking cross-step
compatibility, and revising earlier decisions when a later step has no valid
choice.

**[▶ Live demo](https://srini1506.github.io/silicon-bench/)**

The entire tool runs client-side — no backend, no tracking, no network calls.

### Notes

- All catalog values shown are **illustrative, standards-vocabulary
  placeholders** (JEDEC / ONFI / NVMe / UFS public terminology), not
  vendor-proprietary data.
- This is a front-end demonstration of the decision/backtracking logic. The
  full modeling toolkit (behavioral simulator, open-PDK export flow) is a
  separate project and is not included here.
