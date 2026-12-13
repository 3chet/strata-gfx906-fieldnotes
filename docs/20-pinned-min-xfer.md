# `GPU_PINNED_MIN_XFER_SIZE=1000000`: no decode cost, one unexplained −9%, and it is not a hang fix

> **Short version.** One environment variable, no source change, from PR **#9341** — filed on the same
> card count and the same model as this box. Measured: **decode is flat on long outputs** (48-token
> arm 65.0 → 65.0; `hard_long` 55.40 → 56.90/56.70, **+2.4%**), **one arm reads 9% lower and I cannot
> explain it** (`easy_short` 64 tok: 86.30 → 78.10 / 77.80), and **fill at start dropped from 100–115 s
> to 86 s** on the same binary.
>
> **Status: kept, on probation** — it costs nothing on the metrics that matter and may buy a shorter
> start. **It is not a fix for the two hard hangs.** Our dmesg said *ring hang / BACO*; the PR's case is
> a *compute-queue fence timeout*. Same card count and same model is not the same mechanism.
> Raw: [`r39`](../results/r39-pinned-min-xfer.csv).

---

## 1. Where it comes from

PR **#9341** (open): on **4× MI50, gfx906, Qwen3.8-Flash-Next IQ3_S** — the same card family and the
same pack as this box — multi-card weight loading wedges. Their diagnosis: ROCclr takes userptr *pins*
on pageable source buffers of **≥ 1 MiB**, the pin stalls the transfer path, the compute queue then
fails a fence wait, and the GPU resets. The fix in the PR is a threshold: sources below it are copied
instead of pinned. Their A/B: **4/4 wedge → 0/5**, and fill throughput 372 MB/s against 60–250 MB/s.

Compatibility note in the PR: an explicitly-set environment value always wins (`overwrite=0`), so the
behaviour can be tested **without applying the patch**, as long as the ROCm in use knows the knob.

## 2. Why a plain env var is enough here

Checked before spending a restart:

```
grep -a GPU_PINNED_MIN_XFER_SIZE <rocm>/lib/libamdhip64.so.<version>   → 1 hit
```

The string is in the shipped HIP runtime, so the variable is read at load time; the PR's only job is to
*default* it. Set it in the environment and the default never matters.

## 3. Arms

One binary (0.1.78), same config, same `--pipeline-windows 2`; the only difference is the extra env key.

| metric | A — no pin | PIN, run 1 | PIN, recheck (no restart) |
|---|---:|---:|---:|
| 48-token arm, median of last 3 | 65.0 [65.0, 64.4, 66.4] | 64.9 [64.9, 63.9, 65.6] | **65.0** |
| `easy_long` 900 tok | 96.50 | 98.10 | 93.20 |
| `hard_long` 900 tok | 55.40 | 56.90 | **56.70** |
| `easy_short` 64 tok | **86.30** | 78.10 | 77.80 |
| `hard_short` 64 tok | 57.90 | 58.40 | **59.40** |
| cold prefill 82K | 1021.2 (fresh A) / 1045.3 (warm A) | 1022.7 | — |
| cold prefill 21.8K | 757.3 (fresh A) / 760.0 (warm A) | 730.3 | — |
| fill seconds to ready | 100, 115 | **86** | — |

Definition of "A" matters here, and both readings are shown: **warm A** is the process that had been
up since morning, **fresh A** is the control restart after a later rollback. Comparing against fresh A
is the fair one for prefill, because prefill degrades slightly for a while after a start.

## 4. Verdict on decode: no cost, no win, one cell unexplained

- Long outputs: **+2.4%** (`hard_long`), which is inside the run-to-run spread of this arm; `easy_long`
  is 98.10 then 93.20 against 96.50 — also inside it.
- 48-token arm: **identical to the digit** (65.0 → 65.0), twice.
- **`easy_short` 64 tok is 9% lower in both rounds** (86.30 → 78.10, 77.80). Its three samples are
  tight in A (84.8 / 87.9 / 86.3), so this does not look like noise — and I have no mechanism for a
  transfer-threshold change to cost 9% on a 64-token generation. Acceptance differs (82% vs 78.8%), so
  part of the gap may be the drafted tokens, not the pin.
- Prefill: 21.8K reads 730.3 against 757.3 fresh-A, **−3.6%**; 82K reads 1022.7 against 1021.2, +0.1%.
  One short prefill moving down while the long one does not is the signature of start-up state, not of
  the knob — but it is recorded here rather than smoothed away.

**So: not a decode improvement, and not a 12–22% regression either** (the question that motivated the
test). Keep it only for §5.

## 5. The fill effect

Same binary, same config: **86 s** with the pin against **100 s** and **115 s** without it. n is 1 vs 2,
so this is a signal, not a result — but it is the direction the PR predicts (fewer pin stalls on the
loader path, 372 vs 60–250 MB/s), and it is the one reason the key is still in the config.

**It did not reproduce across versions**: the 0.1.79 start with the same key in place filled in **95 s**.
So the honest description is "one fast start, one normal one, both faster than the slowest 0.1.78 start".
That is why the key is on probation rather than adopted.

## 6. It is not a fix for the hangs — say this out loud

This box has gone down twice (2026-12-01, 2026-12-12). What dmesg recorded both times was a **ring
hang** and a **BACO** transition. What PR #9341 describes is a **compute-queue fence-wait timeout**
followed by a GPU reset. Those are different first failures; a common root is possible and unproven.

The pin is therefore **not** entered anywhere in these notes as "hangs fixed". To test the hypothesis
properly you need a hang *with* the pin set, and a line-by-line comparison of the failure point. A
10-minute sampler was installed to make that possible: it records engine pid, `/metrics` counters,
VRAM, temperature and any new `amdgpu` kernel line (ring / fence / BACO / reset / page fault), plus a
marker when the service's start timestamp changes. **No hang has occurred since, so there is no sample.**
Until there is one, the honest state is: kept for the fill, unrelated to the hang until proven otherwise.

## 7. How to undo it, and the exit criterion

Remove one key (`GPU_PINNED_MIN_XFER_SIZE`) from `env` and restart. Nothing in the build depends on it;
no source change was made for this experiment.

**Drop it if either of these reproduces**: `easy_short` 64 tok stays ~9% below the unpinned arm, or the
fill time lands inside 95–115 s again. With neither the decode win nor a stable fill, the key has no
measured benefit left and should go — being "probably harmless" is not a reason to keep a knob.
