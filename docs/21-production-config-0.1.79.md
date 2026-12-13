# The configuration as it actually runs (2026-12-13, engine 0.1.79)

> **Short version.** [`17`](17-production-config-0.1.72.md) is superseded. **59 args / 50 env**, every
> numeric value preserved, only paths, port and hostname replaced by placeholders. File:
> [`../configs/production-config-0.1.79.json`](../configs/production-config-0.1.79.json).
>
> The interesting part is how little moved: **the 59 args are byte-identical to 0.1.72** and only
> **7 env keys were added, none removed**. Six are the H16 kernel switches of the local patch set, one
> is the transfer threshold from [`20`](20-pinned-min-xfer.md). Everything else that was rejected in
> [`04`](04-what-not-to-tune.md) is still rejected.
>
> ⚠️ **The box is two cards again** (§5). The 12-07 note in [`17 §5`](17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not)
> describes a single-card interlude; this page is measured on 2 × 16 GB.

---

## 1. What moved since 0.1.72

| | 0.1.72 (docs/17) | 0.1.79 (this page) | Why |
|---|---|---|---|
| engine | 0.1.72 | **0.1.79** | upstream v0.2.30 + the same graft and P18 — [`18`](18-upgrade-0.2.30.md) |
| args | 59 | **59**, identical | no new flag earned its place; two 12-13 experiments were refused (§2) |
| env | 43 | **50** | 6 H16 switches + 1 transfer threshold |
| GPUs | 1 × (12-07 interlude) | **2 × 16368 MiB** | the pair is back in the box |
| RAM | 64 GB / 60.72 GiB | **92.2 GiB** | measured 12-13 |

Unchanged and still correct: `--expert-cache 11240`, `--prefill auto:16384`, `--max-context 204800`,
`--kv q4_0`, `--pool-workers 5`, `--pcie-frac 0.3`, `--short-read 256`, `--pipeline-windows 2`,
`--trim-stage-weights`, `layer_split 26`, `parallel: 1`, the 40960 MiB conversation cache with 32 slots,
and the two mandatory keys from [`C19`](07-corrections.md) (`"drafting": "mtp"`, `"sampling": {"temperature": 0}`).

## 2. The seven keys that were added

Six of them select H16 kernel variants that the local P18 patch provides; on an unpatched engine the
same keys are inert (the code path does not exist), so **they are not portable to a stock build**.

| key | value | note |
|---|---|---|
| `STRATA_PF_QKV_H16` | `1` | prefill QKV projection, half-precision float4 path |
| `STRATA_PF_BO_H16` | `1` | prefill B/O projection |
| `STRATA_PF_SHEXP_H16` | `1` | prefill shared-expert matmul |
| `STRATA_PF_LO_H16` | `1` | prefill low-rank leg |
| `STRATA_GDN_Z_H16` | `1` | GDN gate path |
| `STRATA_HC_MIX_H16` | `1` | head-mix |
| `GPU_PINNED_MIN_XFER_SIZE` | `1000000` | not a `STRATA_` key: it is read by the HIP runtime. Measured in [`20`](20-pinned-min-xfer.md); kept for the fill time, **not** as a stability fix |

Refused on 12-13, do not add: **`STRATA_SPLIT_OVERLAP`** with `--pipeline-windows 0` (−11% to −22%
decode, [`19`](19-split-overlap-2cards.md)), and nothing from PR #8124.

## 3. Why the args did not move

The upgrade replaced the binary, not the shape of the run. Both 12-13 experiments were **env-level on
purpose** — one variable, one restart, one rollback — and only one of the two survived its A/B. That is
the pattern this repository keeps arriving at: `--pipeline-windows 2` was the last flag to be adopted,
and the ones tried since have all failed on this card count.

## 4. Baseline this config produces

Same harness as [`18`](18-upgrade-0.2.30.md): 82K cold prompt, 900-token decode budget, six rounds.

| | value |
|---|---|
| cold prefill, 82K | **1025.6 tok/s** (1014.7 / 1025.6 / 1036.1) |
| decode, 900 tok, median | **78.79 – 80.74 tok/s** (two runs after restart) |
| decode, 900 tok, mean | 77.69 / 79.60 |
| start → ready | **95 s** (the 0.1.78 start with the same env: 86 s) |
| VRAM ready | 31,161 MiB across the two cards |
| draft acceptance | 60–87% depending on workload |

## 5. The box

Measured 2026-12-13, replacing the single-card state in [`17 §5`](17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not):

| | value |
|---|---|
| GPUs | **2 × 16368 MiB**, device id `0x66a1` (Vega 20 class), `gpu: [0, 1]` |
| RAM | **92.2 GiB** |
| split | 26 layers, 13 per card |

The single-card interlude of 2026-12-07 was real and the reasoning in [`17 §5`](17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not)
still applies if it recurs: `layer_split 26`, `gpu: [0, 1]` and `--expert-cache 11240` are all derived
from 32 GB of VRAM and none of them survives on 16 GB.

## 6. Copying this file

- **The pack and the model must match.** `--pack` and `--ple-gguf` are a pair; the profile file name
  carries the build id (`expert-profile-iq3s-148.bin`), and an engine of a different version will
  rewrite it.
- **The rocBLAS table is version-bound** (`STRATA_ROCBLAS_TUNING`) — a table filled on one engine
  version is not a gift to the next one, which is why [`04 §8`](04-what-not-to-tune.md) treats the
  `default` rows as a verdict rather than as blanks.
- **Two keys are mandatory and fail silently** if absent — `"drafting": "mtp"` and
  `"sampling": {"temperature": 0}` ([`C19`](07-corrections.md)).
- **Check the temperature on real traffic after any upgrade**, not on a probe: every probe here pins
  `temperature: 0` in the request, which hides a missing `sampling` block.
