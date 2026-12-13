# The configuration as it actually runs (2026-12-07, engine 0.1.72)

> **Short version.** [`16`](16-production-config-0.1.59.md) is superseded. The config below is the one
> the box ran through 2026-12-01 — **59 args, 43 env entries** — with every numeric value preserved and
> only paths, port and hostname replaced by placeholders. File:
> [`../configs/production-config-0.1.72.json`](../configs/production-config-0.1.72.json).
>
> Two things changed that a reader of [`16`](16-production-config-0.1.59.md) cannot guess:
> **the engine moved 0.1.59 → 0.1.72** (upstream v0.2.24 plus the local gfx906 patches), and
> **two config keys became mandatory that were not mandatory before** (§2). Copying the 0.1.59 JSON
> onto 0.1.72 costs about **20% of decode** before you notice anything is wrong — no error, no log line.
>
> ⚠️ **This file is the 2-card config. The box is not currently a 2-card box** (§5). The JSON is
> published as the last measured good state, not as something to paste onto a single card.

---

## 1. What moved since 0.1.59

| | 0.1.59 (docs/16) | 0.1.72 (this page) | Why |
|---|---|---|---|
| `--adapt-every` | `4` | **`2`** | The 4 → 2 re-test held up; part of the same env-class change that took decode 16.96 → 33.00 |
| `--vram-reserve-mib` | `1024` | **`768`** | Re-derived from the slot count after the batch removal; `822` for the later reserve is unchanged |
| `--conversation-cache-slots` | `24` | **`32`** | 32 slots at 40960 MiB; 24 was the pre-`--batch` sizing |
| `--adapt-decay` | absent | **`0.92`** | New in this range; the decay that matches `--adapt-every 2` |
| `--mtp-hnorm` | absent | **`stream`** | Measured **+6.8%** decode; the alternative here is `copy`, which is slower and uses more VRAM |
| `drafting` | absent | **`"mtp"`** | **Mandatory — see §2** |
| `sampling.temperature` | absent | **`0`** | **Mandatory — see §2** |
| args / env | 55 / 45 | **59 / 43** | 13 env keys dropped as rejected, 11 added (§3) |

Everything else — `--expert-cache 11240`, `--prefill auto:16384`, `--max-context 204800`,
`--kv q4_0`, `--pool-workers 5`, `--pcie-frac 0.3`, `--short-read 256`, `--pipeline-windows 2`,
`--trim-stage-weights`, the 40960 MiB conversation cache — is unchanged from docs/16 and still correct.

## 2. Two keys that are not optional any more

Both appeared in upstream **0.2.23**. Neither existed as a hazard on 0.1.59, so neither is in the
0.1.59 JSON. Both fail **silently**.

**`"drafting": "mtp"`.** When the key is absent the server treats it as `auto`, and `auto` prefers
**DFlash2** over MTP. On a layer split DFlash2 is disqualified by the engine (one card + CLI only, see
[`04`](04-what-not-to-tune.md)), so the drafting path ends up somewhere it cannot run at full speed:
**~14% of decode**, with no warning in the log.

**`"sampling": { "temperature": 0 }`.** Since 0.2.23 the greedy allowlist is
`GREEDY_FOR_DRAFTS = { qwen35moe }`. This pack's arch is **`qwen4exp`**, which is not on that list, so
with the block absent, real traffic runs at the served default (0.7, plus penalty) instead of greedy
decoding: **−20% decode on real traffic**. Every probe that hard-codes `temperature: 0` in the request
still measures the old number, which is why this survived several upgrade rounds undetected — the
difference only shows up on traffic that does *not* pin the temperature.

> Rule that came out of this: **after any upgrade, check the temperature on real traffic, not on a
> probe.** `scripts/multiturn_probe.py` sends `temperature: 0` explicitly; add one request that omits it
> and compare.

## 3. The env layer: 13 out, 11 in

Dropped as rejected (kept in the 0.1.59 file for provenance, **do not re-add**):

```
STRATA_IQ_MMVQ_R2   STRATA_IQ_MMVQ_RB   STRATA_IQ_MMVQ_XLDS
STRATA_MMVQ_Q4X4    STRATA_MMVQ_Q6X4    STRATA_MMVQ_WPB   STRATA_MMVQ_XLDS
STRATA_EXP_GU_H2    STRATA_EXP_LDS_Q50   STRATA_EXP_X4     STRATA_GR_DOWN_PF
STRATA_CKPT_BODY_AT STRATA_VERIFY_TIMEOUT_S
```

The seven `MMVQ`/`EXP` keys were the 0.1.59 kernel-variant family; a three-way re-test landed inside
±2.3% (same-config repeat drift on this box), i.e. **+0.8%, noise**. `VERIFY_TIMEOUT_S` was a
diagnostic and is gone with the other two.

Added, all measured adopted:

| Key | Value | Note |
|---|---|---|
| `STRATA_IQ_STAGE_TABLES` | `1` | part of the "+139 slots for free" set; **bitwise identical output** |
| `STRATA_GR_DOWN_TG` | `1` | was `a` in 0.1.59; `a` is the auto path that picks the slow variant here |
| `STRATA_GR_UP_WIDE` | `1` | third of the same free-slot set |
| `STRATA_NO_DOT_X4` | `1` | suppresses a 4-row table that has no usable entry on this ISA |
| `STRATA_ROUTE_TAIL_SKIP` | `7` | ⚠️ **default is 0** — absent costs **6–15%**. Verify `TAIL_SKIP=7 is ON` in the banner |
| `STRATA_GDN_CONVL2` | `1` | GDN conv-L2 path |
| `STRATA_GDN_HEAD` | `1` | GDN head |
| `STRATA_GDN_NOY` | `1` | GDN no-Y |
| `STRATA_GDN_PP` | `2` | GDN pipeline depth |
| `STRATA_CVEC_FUSE` | `1` | fused cvec |
| `STRATA_TOPK_REG_MIN_BLOCKS` | `4096` | top-k register threshold |

45 − 13 + 11 = **43**, which is what the running config reports.

## 4. Values that are still this machine's, not yours

Unchanged from [`16 §4`](16-production-config-0.1.59.md#4-values-that-are-this-machines-not-yours), and
worth repeating because the config file is the thing people copy:

- `--expert-cache 11240` and both `--vram-reserve-*` — derived from 2 × 16 GB.
- `--conversation-cache-mib 40960` — sized against **80 GB** of RAM and a ~58 GiB page cache. On a
  61–64 GB machine this drives the box into swap; see §5 for why that matters now.
- `layer_split: 26` — a layer boundary, not a percentage.
- `STRATA_ROCBLAS_TUNING` — the solutions are bound to one rocBLAS build.
- `--mtp` and `data/expert-profile-*.bin` — learned artifacts from this traffic distribution.
- `--adapt-every 2` — machine-specific; 2 is this box's value, not a universal one.

## 5. ⚠️ The box is currently single-card, and this config is not

> **Update 2026-12-13: it is a two-card box again** — 2 × 16368 MiB, 92.2 GiB RAM, and the config below
> ran on it unchanged (with engine 0.1.79 and 7 extra env keys) through 2026-12-13. The current snapshot
> and its baseline are [`21`](21-production-config-0.1.79.md). Everything in this section describes the
> 2026-12-07 single-card state and is kept because the reasoning applies again if the pair leaves.

Measured 2026-12-07, after a hardware change that is not otherwise documented here:

| | docs/16 (2026-11-12) | measured 2026-12-07 |
|---|---|---|
| GPUs | 2 × Radeon Pro VII 16 GB | **1 ×**, link **Gen3 ×8** |
| RAM | 80 GB, 4 DIMMs | **64 GB, 3 DIMMs** (one slot empty), **1866 MT/s**, no ECC |
| Visible | ~76 GiB | **60.72 GiB** |

Consequences a reader must not miss:

1. **`gpu: [0, 1]`, `layer_split: 26` and `--expert-cache 11240` cannot run on one card.** The slot
   count and the split are both derived from 32 GB of total VRAM; on 16 GB the placement search is
   asked for something that does not exist.
2. **40 GiB of conversation cache against 60.7 GiB of RAM leaves ~20 GiB** for the page cache that
   `--mmap-experts` depends on, where the published sizing assumed 58 GiB of headroom. Expect prefill
   to collapse before the slot count does.
3. The engine is **not running** in this state — the service is stopped, and the numbers on this page
   are from **2026-12-01**, the last period the 2-card config was live.

So: the JSON is a faithful snapshot of the last good 2-card state. It is **not** a config to adopt on a
single card, and the single-card numbers do not exist yet — do not infer them from these.

## 6. Baseline this config produced (2026-12-01, 2 cards, engine 0.1.72)

| metric | value | basis |
|---|---|---|
| Decode, real traffic | **52.3 tok/s** [51.5, 52.9] | 378 requests / 23.2 M tokens, bootstrap CI |
| Expert-cache hit | **94.3%** | same window |
| Draft acceptance | **78.8%** | same window |
| Prefill, zero-reuse | 348 @ 4K · 503 @ 8K · **550 @ 16K** · 734 @ 32K · 921 @ 100K | cold fixture, tok/s |
| Warm TTFT, 80–100K continuation | **2.2–2.4 s** | at the attention-recompute floor |
| KV restore | median **208 ms**, 99.96% of KV streamed from VRAM | 204800 context, `--kv q4_0` |

Two caveats that have cost this repository real time before:

- These are **hot, real-traffic** numbers. The 66–71 tok/s figures in older pages are cold probe runs
  and are not comparable — see [`07 §C6`](07-corrections.md#c6-version-labels-on-every-absolute).
- Prefill rises with prompt length (348 → 921). A single "prefill tok/s" number without a length is
  meaningless.

## 7. Verification checklist

1. Fill the placeholders; `port` must be an integer before the loader will accept the file.
2. Start one engine. Confirm the banner says `TAIL_SKIP=7 is ON` and pipeline windows **enabled**.
3. Confirm `drafting: mtp` took effect — the DONE line must report non-zero draft rounds. `0 0` there
   means the drafter did not load.
4. Send one request **without** `temperature` and compare its decode against one that pins `0`. If they
   differ by ~20%, the `sampling` block is missing or malformed.
5. Check the expert slot count against your own VRAM before trusting `--expert-cache 11240`.
6. Only call a difference real at **≥5%**, in one process, adjacent windows, median of ≥6 per arm.

---

*Captured 2026-12-07 from the config file that ran 2026-12-01 on engine 0.1.72
(`v0.2.24` upstream + local gfx906 patches). Redaction gate: `audit-redaction.ps1 -Strict`.*
