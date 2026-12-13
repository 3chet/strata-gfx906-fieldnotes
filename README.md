# Strata on 2× Radeon Pro VII (gfx906): field notes

**English** · [简体中文](README.zh-CN.md)

**This is not an installation guide.** The Strata project already has one, and it is good:
[docs/INSTALL.md](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md) and
[docs/OLDER_GPUS.md](https://github.com/Niko1221/Strata/blob/main/docs/OLDER_GPUS.md) cover the gfx906 build
(`-DSTRATA_HIP_GFX906=ON`) better than I could.

This repository is the part that is **missing** from those docs: what happens *after* it runs —
**how to measure it without fooling yourself, and which knobs to leave alone.**

Everything here was measured on one machine over several days of A/B runs, and every rejected
setting carries its counter-evidence. Roughly **80% of the settings I tried made things worse or did
nothing**. That ratio is the useful part.

> ⚠️ **If you are here to copy a config, read [`docs/07-corrections.md`](docs/07-corrections.md) first.**
> Two recommendations that were published here were wrong: `--batch 2` should be **deleted**, and
> `--max-context 131072` was **reverted**. Fixing the first is worth **13–16% of the expert cache**;
> the second means you would be trading context for slots you no longer need.
>
> **And as of 2026-10-23 there is a bigger correction: the decode figure was wrong.** This repository
> spent four days arguing that the larger model "decodes at 38 tok/s and therefore costs 14%". The
> 38 came from a harness that rotated six unrelated prompts, i.e. a **cold prefix at 0% reuse**. The
> same engine on a real conversation decodes **44–48 tok/s**, up to 49. Measured properly, the model
> upgrade was a net win. See [`docs/12-multiturn-probe.md`](docs/12-multiturn-probe.md).
>
> **The canonical config is now [`configs/production-config-0.1.79.json`](configs/production-config-0.1.79.json)**
> (2026-12-13, engine 0.1.79), with a walkthrough in [`docs/21`](docs/21-production-config-0.1.79.md). The 0.1.59
> file is kept as history and **must not be copied onto anything newer** — it lacks two keys that became
> mandatory in upstream 0.2.23 ([`C19`](docs/07-corrections.md)). Two earlier verdicts were already reversed here
> (`--aux-cpus auto` removed, `parallel` back to `1`) — see [`C17`](docs/07-corrections.md).
> **If you want the config, take the JSON, not the prose.**

---

## 2026-12-13: v0.2.30 (engine 0.1.79), and two env experiments that did not pay

| | |
|---|---|
| **New engine, same config** | v0.2.29 → **v0.2.30** (0.1.78 → **0.1.79**). Decode 900 tok median **74.40 → 78.79 / 80.74** (+5.9% / +8.5%); 82K cold prefill **1025.4 → 1025.6** — nothing. Rebuilt as 181 upstream changes plus the same 247-file graft and P18, then verified **blob by blob** against the tag (2983 files, 0 differing) — [`docs/18`](docs/18-upgrade-0.2.30.md) |
| **`STRATA_SPLIT_OVERLAP` is closed for two cards** | It is off whenever `--pipeline-windows` is on, so testing it means trading pw2 for pw0. Measured: **−11% to −22% decode**, prefill flat. The 53 → 70.1 tok/s in upstream's `MULTI_GPU.md` is 2× **7900 XTX**; PR #8124's +11.35% is **4 cards**, and its own CUDA 2-card control was −3.9% / −2.2% — [`docs/19`](docs/19-split-overlap-2cards.md) |
| **`GPU_PINNED_MIN_XFER_SIZE` is kept, but not as a hang fix** | 48-token arm 65.0 → 65.0; `hard_long` +2.4%; **`easy_short` −9%, unexplained**; fill 100–115 s → **86 s** (95 s on 0.1.79, so not stable). Our two hangs logged *ring hang / BACO*; PR #9341's case is a *fence-wait timeout* — same card count is not the same mechanism, and no hang has occurred since to compare — [`docs/20`](docs/20-pinned-min-xfer.md) |
| **New canonical config** | [`configs/production-config-0.1.79.json`](configs/production-config-0.1.79.json) — **59 args, identical to 0.1.72 / 50 env**. The 7 added keys are six H16 kernel switches plus the transfer threshold. Walkthrough: [`docs/21`](docs/21-production-config-0.1.79.md) |
| **The box is two cards again** | **2 × 16368 MiB**, **92.2 GiB** RAM as of 2026-12-13. The 12-07 single-card interlude is recorded in [`docs/17 §5`](docs/17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not) and still applies if it recurs |
| **Upstream still has no gfx906 target** | 0.2.30 ships engine bundles for **rdna2 / rdna3 / rx6000 / 7900 / 9070 / halo** only, and the release note says the other engine families are carried unchanged. The three HIP commits in this range are `--kv-grow`, q4-lite and gfx11/12 WMMA — none of them reaches this path |

---

## 2026-12-07: engine 0.1.72, and two keys that became mandatory

| | |
|---|---|
| **A new config file** | [`configs/production-config-0.1.72.json`](configs/production-config-0.1.72.json) — **59 args / 43 env**, walkthrough in [`docs/17`](docs/17-production-config-0.1.72.md). The 0.1.59 file has been **withdrawn** ([`C20`](docs/07-corrections.md)); its walkthrough stays as [`docs/16`](docs/16-production-config-0.1.59.md) |
| **Two keys are not optional any more** | Since upstream **0.2.23**, a config without `"drafting": "mtp"` loses **≈14%** (the default prefers DFlash2, which a layer split disqualifies) and one without `"sampling": {"temperature": 0}` loses **≈20% on real traffic** (the greedy allowlist is `qwen35moe`; this pack is `qwen4exp`). Neither prints a warning. See [`C19`](docs/07-corrections.md) |
| **`--pipeline-windows 2` is adopted, not rejected** | The TL;DR table below said −26.6%; that arm was measuring a flag `--batch` had silently disabled. Corrected in place — [`C18`](docs/07-corrections.md) |
| **Upstream is four releases ahead and it does not matter** | v0.2.24 → **v0.2.28** (2026-12-05). Every engine change in that range is **q4lite (Qwen4-lite), CUDA and SYCL**; `engine/src/qwen35` — the path this pack runs — last moved **2026-11-30**. Nothing reaches gfx906 |
| **The box changed underneath the notes** | **1 card** (not 2) and **64 GB / 60.72 GiB** (not 80) as of 2026-12-07, and the 2-card config does not run on it. Read [`docs/17 §5`](docs/17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not) before copying anything |

**Baseline this config produced (2026-12-01, 2 cards, 0.1.72):** decode **52.3 tok/s** [51.5, 52.9] on
real traffic (378 requests / 23.2 M tokens), expert-cache hit **94.3%**, draft acceptance **78.8%**;
zero-reuse prefill **348 @ 4K / 503 @ 8K / 550 @ 16K / 734 @ 32K / 921 @ 100K**; warm TTFT on an
80–100K continuation **2.2–2.4 s**. Full table in [`docs/17 §6`](docs/17-production-config-0.1.72.md).

---

## 2026-11-12: the config, as it actually runs

| | |
|---|---|
| **A real config file** | [`docs/16`](docs/16-production-config-0.1.59.md) — the running config with **55 args / 45 env values preserved**, only paths, port and hostname redacted. The JSON snapshot itself was **withdrawn 2026-12-07** ([`C20`](docs/07-corrections.md)); the current file is [`configs/production-config-0.1.72.json`](configs/production-config-0.1.72.json) |
| **Two corrections** | `--aux-cpus auto` **removed** (it hard-pins prefill threads: **~61% prefill loss** on 0.1.59), and `parallel` **back to `1`** (two-stream re-test: 75.13 combined but −13.3% single-stream). Recorded as [`C17`](docs/07-corrections.md) |
| **Engine** | 0.1.48 → **0.1.59** since the 10-23 notes (v0.2.13 plus 11 local gfx906 patches). Decode **56.2 tok/s** hot, measured ceiling **59.1**; prefill **845** at 71K tokens |
| **The parameter layer is closed** | No untried flag left above ~1%. What remains is structural: **36% of each decode window is GPU idle** on host-side work, and `wait` alone is 72.6% of 26.80 ms |
| **What to copy** | The JSON, not the October prose. Machine-specific values (expert slots, the 40 GiB cache budget, `layer_split 26`, the version-bound rocBLAS table) are flagged in [`docs/16 §4`](docs/16-production-config-0.1.59.md) |

Redaction gate `scripts/audit-redaction.ps1 -Strict` re-run before this push.

---

## 2026-11-02: what changed, in five lines

| | |
|---|---|
| **The last knob** | `--aux-cpus auto` was **+1.26%** and "now in production" — **⚠️ reversed 2026-11-12 (C17): this flag has been removed.** It hard-pins prefill helper threads and later measured a **~61% prefill loss** (519 → 838 tok/s after removal). The original +1.26% was real for that 900-token decode window and did not generalise. See [`docs/16 §5`](docs/16-production-config-0.1.59.md). `--pool-tasks 64` and `STRATA_POOL_SPIN_US=50000` are both **slower** |
| **A retracted project** | "Overlap the CPU pool with the GPU for +18–27%" — **already implemented** (`expert_source.cpp:3720`), and worth **+6–7%** at most because 67% of the CPU share is structurally exposed. Cancelled, not deferred |
| **The methods fix** | Two standard instruments cannot resolve 1–3%: decode A/B across a restart (the ramp is **3.7 tok/s**, and a ten-minute effect, not five requests) and any **single** component of the window. Sum all four, stay in one process: reproducible to **0.19–0.57%** |
| **A negative result on clocks** | Decode runs at the **lowest** DPM state 56% of the time. Forcing `high` locks memory at 1000 MHz and almost triples high-`sclk` residency — decode **46.75 → 46.10**. Not clock-bound either |
| **Community kernels** | Three gfx906 patches from a public fork: **0 anchor hits**, because the mechanisms are already in this engine and stricter (`native_gdn.cu`, `native_mmvq.cu`). The one real gap is the unused `sdot4`/`v_dot2`, and it pays only on Q4_0 |

Full write-ups: [`docs/14`](docs/14-host-side-switches.md) (the knobs and the two instruments) ·
[`docs/15`](docs/15-why-decode-stops.md) (the ceiling, and four explanations that do not survive).

> **Scope note.** Between 10-23 and 11-02 the box also changed underneath this repository: engine
> 0.1.48 → **0.1.55**, pack IQ3_XXS → **IQ3_S**, RAM 48 → **80 GB**, `parallel: 1` → **`2`**,
> context → 204800. Those are not written up here. The hardware table below is updated to the current
> state and the historical tables keep their own version labels — see the version discipline note there.
>
> **Update 2026-11-12:** engine is now **0.1.59** and `parallel` is **back to `1`** — the `2` above
> was reverted. The running config of that era is written out in
> [`docs/16`](docs/16-production-config-0.1.59.md); its JSON snapshot has since been withdrawn.

---

## 2026-10-23: what changed, in five lines

| | |
|---|---|
| **Engine** | 0.1.46 → **0.1.48.1** (upstream v0.2.1 → v0.2.3.1, 428 commits). Decode flat, prefill −2%, build needs **2 missing HIP defines** upstream never noticed |
| **The payoff** | Resume a 46K session after an interruption: **69.8 s → 3.2 s**. The conversation cache is finally usable — the old "22 MB/s, never enable it" verdict was measuring 0.1.45 |
| **The methods fix** | Decode is **44–48**, not 38. The six-case rotation harness measures a cold prefix; production reuses 99% of the prompt |
| **Long context** | Prefill *rises* with length: 655 tok/s at 32K, 680 at 68K, **715 at 130K**. Per follow-up cost inside a 55K session: **4 s** |
| **DFlash2** | Unusable here, and not for the reason you would guess: the engine hard-gates it to `one card + CLI` (no `--serve`, no `--batch`, no layer split) |

Full write-ups: [`docs/12`](docs/12-multiturn-probe.md) · [`docs/13`](docs/13-engine-0.1.48.md).

---

## TL;DR — the settings we tried, and where they landed

| Candidate | Verdict | One-line reason |
|---|---|---|
| **`--batch 2` → `parallel: 1`** | ✅ **adopted** | Production overlapped in 0.1–1.4% of requests. Deleting it won **+13–16% expert slots** at zero cost |
| **`STRATA_PREFILL_RING=384`** | ✅ **adopted** | A layer split silently shrinks the ring to 96. Restoring 384 = **+3.8% prefill**, **zero resident VRAM** |
| `--prefill auto:16384` | ✅ **kept** | Matched with ring 384. 8192 ties it; **20992 is −25.4%** (t = −6.11) |
| `--max-context 131072` | ⚠️ **reverted** | The same context now yields 13,767 slots vs 12,377 at 131072 — dropping `--batch` bought more than lowering the context |
| `--pipeline-windows 2` | ✅ **adopted** *(corrected 12-07 — [`C18`](docs/07-corrections.md))* | The ❌ originally recorded here measured a flag that `--batch` had **silently disabled**; without `--batch` it is **+10–18%**, and it has been in the config since |
| `--conversation-cache-mib` | ⚠️ **pinned, not obsolete** *(corrected 12-07)* | The ⛔ below was written while the cache self-sized from free RAM on a 48 GB box. The running config pins **40960 MiB / 32 slots**: on a machine that also needs a ~58 GiB page cache for `--mmap-experts`, self-sizing picks wrong and prefill collapses |
| `--lookup-chain 3` | ❌ rejected | Adds 3.5 draft tokens/request on prose; acceptance falls 82.1% → 79.6%; throughput +0.08 tok/s |
| `--suffix-draft 0` | ❌ rejected | −6.7% on echo, 1.7× the noise floor. The default (3) is doing real work |
| `--mtp-q4 all` | ❌ rejected | Draft layer **grows** 912 → 949 MiB. The Q4 copy is loaded *in addition*, not instead |
| `--prefill-head-alias` | 🚫 unavailable | Source refuses it here: layer split and `short_read` both disqualify |
| `--pool-workers` | 🚫 no headroom | 6 physical cores, 5 workers + host already use them all. Above 5 the surplus worker gets `core = -1` and is **silently left unpinned** — not an experiment |
| **`--aux-cpus auto`** | ⚠️ **reverted 11-12** | The **−1.26%** on the four-component decode window was real on 0.1.55, but on 0.1.59 the flag hard-pins prefill threads and costs **~61% prefill throughput**. Removed — see [`C17`](docs/07-corrections.md) |
| `--pool-tasks 64` | ❌ rejected | **+8.2%** on `pool + plan`. A task is a **row** (~26,880 per layer), not an expert, so 18 already leaves a one-task tail — finer only multiplies atomic contention |
| `STRATA_POOL_SPIN_US=50000` | ❌ rejected | +0.62% on top of `--aux-cpus auto`. A spinning worker holds its core; the 20 ms default is right |
| `--batch 3` | ❌ rejected | Peak concurrency is 2; 3 costs 0.69 GiB and 123 slots |
| `--kv-grow` | 🚫 unavailable | Requires `!multi_gpu` (`generate.cpp:4397`) — a layer split disqualifies it |
| `--kv-resident 40960` | ❌ rejected | **+3.9% slots for −6.9% decode**. A long-context token reads ~3.3 GiB of KV over PCIe ⇒ single-digit tok/s. (It also produced the wrong "KV is 0.47 GiB" — the real figure is **8.44 GiB**, see [`docs/07`](docs/07-corrections.md) C13) |
| `--expert-cache-per-layer` | 🚫 closed | This box is already PROFILE-resident at 98–99% hit; the flag sizes `slots = q·48`, so it is not a clean A/B |
| `--calibrate` | 🚫 not applicable | It tunes `pcie_frac` / `spec_min_p` / `pool_workers` / `adapt` — all four are already settled, and it does not touch the prefill pipe |
| `--prefill-pipe 2` | ❌ rejected | 32K prompt: 46 s → **385 s** (−88% prefill), decode untouched. Same parameter family as `--pipeline-windows`; R must be calibrated, not guessed |
| `--spec-min-p 0.5` | ❌ rejected | Acceptance **0.845 → 0.720**. Lowering it widens the draft window, and under pure greedy every rejected draft is wasted work |
| `--mtp-q4 proj` | ❌ rejected | Slots **11,207 → 11,189**: drafting a saving below the granularity of one slot, while quantisation noise costs acceptance |
| `STRATA_IO_PREFETCH=1` | ❌ rejected | Identical decode (38.15 both arms) and **33 fewer slots** — the prefetch buffer is taken out of the expert pool. Correct only when the pack is *not* fully resident |
| `STRATA_SPEC_COST=1` | 🚫 not detected | +2.4% at 8K, +1.5% at 55K, both inside the ±4–8% floor, and both times runs 1–2 looked good and run 3 collapsed. Not adopted |
| `--expert-cache 11240` (pin it) | ✅ **adopted** | `auto` recomputes the slot count on every restart (11,049 / 11,189 / 11,240 observed) — pin `N` before any A/B. Note `N` is a **ceiling**: VRAM wins, so an arm may land 33 slots lower |
| DFlash2 drafter | 🚫 **unavailable** | `generate.cpp:5478` gates it to one card + CLI: `--serve`, `--batch` or a layer split each disable it. Also 330 MiB short on VRAM, and the checkpoints it needs sit on both cards |
| Q4_0 / IQ4_XS pack | ⛔ **closed** | IQ4_XS measured **−14–18%** decode. Q4_0: blob ×1.83 ⇒ a ~88.8 GB pack against a ~67 GB page-cache budget, slots **−45%**, `pool + plan` ×2 ⇒ expected **25–32 tok/s**. Quality trade, not a speed one — see [`docs/15 §5`](docs/15-why-decode-stops.md) |
| `STRATA_EMB_REUSE_ACCOUNT=1` | 🚫 no mechanism | Both of its outlets are pinned by this config (`--prefill auto:16384` and the env ring) |
| `rocBLAS` table filling | ❌ rejected | `default` rows are the calibrator's verdict, not blanks |

Full evidence for each: [`docs/04-what-not-to-tune.md`](docs/04-what-not-to-tune.md).
The three positive results have their own files:
[`docs/08`](docs/08-prefill-rings-and-chunks.md) (the ring),
[`docs/09`](docs/09-concurrency.md) (concurrency) and
[`docs/10`](docs/10-prefix-cache.md) (the conversation cache).

---

## The one thing to read first

If you only read one section of this repository, read
**[`docs/02-methodology.md`](docs/02-methodology.md)**.
If you only read one *other* section, read [`docs/07-corrections.md`](docs/07-corrections.md) —
it is where two of the recommendations below are taken back.

> **Decode throughput on this class of hardware has a ~5-request cold-start ramp
> after every restart *and after every workload change*.**
> Measuring from sample 1 gives you a number that is 30–40% too low, and worse,
> the bias differs per arm — so an A/B built on it produces confident nonsense.

My first A/B concluded "no difference" for the wrong reason: the within-arm spread
(32–44%) was larger than the effect I was chasing. The instrument was blunt, not the
setting neutral. Fixing that changed the verdicts.

---

## Hardware and baseline

> **2026-12-07:** the rows below are the **2026-11-02 … 11-12** state — 2 cards, 80 GB, engine 0.1.55.
> Current: **1 card, 64 GB / 60.72 GiB, engine 0.1.72** — see
> [`docs/17 §5`](docs/17-production-config-0.1.72.md#5--the-box-is-currently-single-card-and-this-config-is-not).
> Nothing in the 2-card numbers transfers to the single-card state; they have not been re-measured yet.

| | |
|---|---|
| GPUs | 2× AMD Radeon Pro VII 16 GB (gfx906, **no `sramecc-`, xnack-**) — *(1 card since 2026-12-07)* |
| CPU | AMD Ryzen 5 2600 — **6 physical cores / 12 threads**, no AVX-512 (AVX2 only) |
| RAM | 80 GB (32+16+16+16 @ 2133 MT/s) at this point; 48 GB (8+16+8+16 @ 1866) for r17–r33; **64 GB / 3 DIMMs / 1866 MT/s / 60.72 GiB visible** from 2026-12-07 |
| Model | Qwen3.8-Flash-Next, **IQ3_S**, ~48.5 GB mmap'd. r17–r33 measured **IQ3_XXS**, ~47 GB |
| Engine | **0.1.55** at the time of these rows; **0.1.72** (upstream v0.2.24 + the local gfx906 patches) since 2026-12-02. r27–r33 on 0.1.46/0.1.48; r17/r18 on 0.1.44.1 (`build-714`) |
| Split | `--layer-split auto` → layers 0–25 / 26–47 with `parallel: 2` — **`parallel` was reverted to `1` on 2026-11-12** ([`C17`](docs/07-corrections.md)). r17–r33 ran `parallel: 1` |

**Current baseline (0.1.55, IQ3_S, `parallel: 2`, 900-token requests):** single stream **47.8 tok/s**
at hit 0.975, two streams **82–84 tok/s** combined (1.95×). Prefill: 485 at 8K, 505–520 at 16K,
570 at 20K, 654 at 33K, **820–865 at 74K**. 11,958 expert slots, `vram_free` 848 MiB.
The single-stream figure needs **~10 minutes after a restart** to get there — see
[`docs/14 §1`](docs/14-host-side-switches.md).

> **Version discipline.** Every absolute number here carries the engine version it came from.
> ✓/✗ verdicts are about mechanisms and travel between builds; tok/s does not.
> See [`docs/07 §C6`](docs/07-corrections.md#c6-version-labels-on-every-absolute).

Steady-state numbers from this box (measured, not quoted). **Do not compare across columns** — the
workloads and prompt lengths differ, and that is the point of listing them separately.

| Metric | 0.1.44.1, `--batch 2` | **0.1.45, `parallel: 1`** |
|---|---|---|
| Decode, 128–192 tok workloads | 49–52 (`count`), 56–60 (`echo`), 42.8–43.6 (`prose`) | 44.3–44.7 on 256-token prose (different workload) |
| Prefill, mixed prompts ≥4K | **485 tok/s** median (n=416) | not re-measured |
| Prefill, **32K fixed fixture** | — | **682.7 tok/s** median (n=7, ring 384) |
| Expert slots @ 163840 | 11,820 | **13,767** |
| Coverage | 13,900 / 24,576 (89.1%) | **13,952 / 24,576 (91.9%)** |
| Layer-split `K` | 20 | **16** (predicted 57.0 ms/window) |

> ⚠️ **Do not use "prefill tok/s" from reused requests as a capability number.**
> The engine reports `fresh_tokens / read_ms`. A request that reused 99% of its
> prompt reads 50 tokens in 1350 ms and reports 37 tok/s. That is a small workload,
> not a slow prefill. I have seen 21,434 tok/s quoted this way — it is noise.

---

## Repository layout

```
docs/
  01-hardware-and-baseline.md   what the machine is, and the numbers it should produce
  02-methodology.md             ★ the ramp, the A/B protocol, how to compute your own resolution
  03-readings.md                every measurement that a verdict rests on
  04-what-not-to-tune.md        ★ the rejections, with counter-evidence
  05-restart-runbook.md         ★ and the way `systemctl restart` can take your service down
  06-reproduce.md               how to re-run any of this on your own box
  07-corrections.md             ★ what I got wrong, and the evidence that overturns it
  08-prefill-rings-and-chunks.md  ★ the ring is 96 after a layer split; 384 is the free +3.8%
  09-concurrency.md             pipeline windows, `parallel: 1` vs `2`, and what 64 GB buys
  10-prefix-cache.md            reuse is 0.5 s or 55 s, never "sometimes slow"
  11-long-context-and-verify-timeout.md  ★ why a 100K session dies, and the log line that misleads
  12-multiturn-probe.md         ★ decode is 44–48, not 38 — the harness was measuring a cold prefix
  13-engine-0.1.48.md           ★ upgrading to 0.1.48.1: what it costs, and the 70 s → 3 s payoff
  14-host-side-switches.md      ★ the last three knobs, and the two instruments that were lying
  15-why-decode-stops.md        ★ the ceiling: four explanations that do not survive, two that do
  16-production-config-0.1.59.md  the 11-12 config; superseded by 17, kept as history
  17-production-config-0.1.72.md  the config as it ran on 12-07; two mandatory keys, and the single-card warning
  18-upgrade-0.2.30.md          ★ v0.2.30 / 0.1.79: +6–8% decode, prefill unchanged, tree verified per blob
  19-split-overlap-2cards.md    ★ the overlap knob is off beside pipelining; measured −11% to −22%
  20-pinned-min-xfer.md         one env key: no decode cost, one −9% cell, a faster fill, not a hang fix
  21-production-config-0.1.79.md  ★ the config as it runs now; 7 new env keys, two cards
configs/
  production-config-0.1.79.json  ★ redacted snapshot: 59 args / 50 env, placeholders for paths + port
scripts/
  measure_steady.sh             decode: pre-condition + measure, with the hit-rate plateau check
  measure_prefill.py            prefill: nonce per request, `reused == 0` enforced, reads /metrics
  multiturn_probe.py            ★ same-prefix multi-turn probe: `reused`, hit and decode per turn
  apply_config_safely.sh        edit → assert → stop → drain → start → prove, with rollback
results/
  README.md                     what the columns mean, and how to re-derive every table
  r17-lookup-chain-8arms.csv          312 rows · --lookup-chain 3 vs default · 8 arms
  r18-suffix-draft-mtp-q4-8arms.csv   312 rows · --suffix-draft 0 x --mtp-q4 all · 2x2 · 8 arms
  r19-prefill-chunk-4arms.csv         28 rows · chunk 16384 / 8192 / 20992, n=7 each
  r20-prefix-reuse.csv                9 rows · reuse is 0.48 s, eviction is 55 s
  r21-checkpoint-eviction.csv         9 rows · any other prompt discards the checkpoint
  r22-conversation-cache.csv          12 rows · budget 768 (fails) vs 1280 (works)
  r23-conversation-cache-multiplexed.csv  12 rows · 4 arms · the same flag on a multiplexed client
  r24-kv-resident.csv                 2 rows · --kv-resident 40960: +3.9% slots, −6.9% decode
  r25-long-context-restore.csv        3 rows · the 104K request that died, and one that did not
  r26-conversation-cache-rollback.csv 5 rows · why r23's flag came back off: 84 → 22 MB/s past ~600 MB
  r27-stage-tuning-arms.csv           10 arms · the 2026-10-23 campaign: 3 adopted knobs + 5 rejections
  r28-fixed-cache-io-prefetch.csv     2 arms · STRATA_IO_PREFETCH: same decode, 33 fewer slots
  r29-long-prefill.csv                4 rows · 66K and 123K prompts: prefill rises with length (675 → 716)
  r30-multiturn-probe.csv             11 rows · same-prefix sessions: 8K → 47.6, 55K → 44.8 tok/s
  r31-interleaved-session.csv         8 rows · a 46K session interrupted by 3K: 69.8 s vs 3.2 s
  r32-v148-abba.csv                   6 rows · 0.1.46 vs 0.1.48 (+ SPEC_COST 0/1), ABBA, 3 rounds each
  r33-v148-prefill-68k.csv            4 rows · the −2% prefill cost of "prompt path borrows slots"
  r34-host-side-switches.csv          5 arms · the last three knobs, on the four-component window sum
  r35-pool-tasks-and-plan.csv         2 arms · --pool-tasks 64: +8.2% on the component it targets
  r36-pool-exposure.csv               2 arms · workers 5 → 2: 67% of the CPU's expert share is exposed
  r37-gpu-clock.csv                   2 arms × 110 samples · DPM auto vs forced high: decode unchanged
```

---

## What is specific to gfx906, and what generalises

**Specific to this card / this build** (do not assume it transfers):

- `--mtp-q4` behaviour (the Q4 copy being additive) is a property of this build's loader.
- `--prefill-head-alias` refusal is a combination of *this* config (layer split + `short_read`).
- Absolute tok/s numbers, and the `K` the placement search picks (it moved 20 → 16 between builds).
- The exact chunk where the ring saturates (20992 here) — it follows from `384 slots × layers`, so a
  different ring or a different expert count moves the cliff.
- **The DPM governor treats decode as a light load** — 56% of samples at the lowest `sclk` state, 43% at
  the lowest `mclk`. Forcing `high` triple the high-clock residency and changed decode by **−1.4%**.
  Whether your card upclocks differently is worth one 5-minute check, not an assumption either way
  (`docs/15 §3`).

**Generalises to any Strata box, and to many live-service A/B studies:**

- The cold-start ramp and the need for pre-conditioning (docs/02).
- **Process age is a variance input, not a constant** — a 40 h process had 2.7× the spread of a fresh one
  at identical config, with the same median. Restart before *both* arms (`docs/07 §G1`).
- "Within-arm spread ≥ between-arm difference ⇒ noise" as a decision rule.
- Two same-config arms as a *measured* null, instead of an assumed one.
- **A restart destroys effects smaller than ~3%, and "discard 5 requests" does not fix it.** The ramp
  here is a **ten-minute** process-level effect worth **3.7 tok/s**, not a warm-up worth five requests.
  A/B in one process wherever the flag allows it; when it does not, see the next line (`docs/14 §1`).
- **A window split is one measurement, not four.** A cheaper pool makes the GPU start earlier, which
  raises `wait` and absorbs the gain, so any single component drifts with the hit rate: one flag read
  **−5.1%** and then **+3.0%**. Sum `wait + pool + plan + staging + commit`, and quote the within-batch
  spread next to the between-arm difference (`docs/14 §2`).
- **Before building an overlap, check whether the engine already publishes early.** A plausible reading
  of two adjacent lines at the call site produced a "+18–27%" project for something implemented one
  layer down, worth +6–7%, with a comment saying so (`docs/07 §C14`).
- **A layer split silently shrinks the prefill ring** to 96; one env var puts it back (`docs/08`).
- **The prefix cache is all-or-nothing** — a 1,986-token request discards a 38K checkpoint as
  completely as a 68K one (`docs/10`).
- **Your benchmark prompt is an evictor** — do not measure against a live service and then log the
  next production request as production latency.
- **`reading the prompt: N of M` counts reused tokens, not read ones.** 103,976 of 103,983 meant
  **7** tokens were read. The log is a progress display; `/metrics` is the measurement (`docs/11`).
- **The 5-second GPU wait behind `verify: timed out` is hard-coded, and disabling it is worse.** Fix
  why the GPU is slow, not the check (`docs/11`).
- **A verdict about a cache is a verdict about a workload, and workloads change.** "Serial client, so
  parking is wasted" was true on Monday and false on Wednesday, same binary, same config. Write the
  traffic shape next to the verdict (`docs/07 §C7`).
- The restart hazard: `ExecStop` may not kill the engine child (docs/05).
- GPU memory is reclaimed **asynchronously** after the process exits — poll for it.
- **A flag can be silently overridden** — `--pipeline-windows` was reset to 0 by `--batch` with no
  log line on the auto path. Check the banner, not the argument you passed.

---

## Open items

- **The prefill path has never been taken apart.** Decode is closed ([`docs/15 §6`](docs/15-why-decode-stops.md)),
  but the upstream source itself notes that at 32K `qsa attn` is 21% of the prompt and instruction-issue
  bound at 3.4 TFLOP/s. One run of `STRATA_PREFILL_TIMING=1` settles it: **a segment above 20% justifies
  a custom kernel, below 10% drop the idea.** It affects time-to-first-token on long prompts, not tg.
- **The CPU side has one solution left, not two.** A faster CPU on the same socket (+15–18%, one day,
  reversible; Zen3 removes the 256-bit split *and* the CCX boundary, so that is likely a floor). The
  hand-written AVX2 kernel is **closed** — see [`docs/15 §7`](docs/15-why-decode-stops.md): the old
  "24.5% of peak" divided an int8 measurement by an FP32 peak, the CPU share is only 14.3% of the
  window, and every software lever on this ISA is already pulled.
- **One number would reopen the kernel question**: a CPU-only bench showing IQ2_S/Q2_0 at real byte
  rates here. Measured is 1.19 GB/s per core; the source comment claims ~5 GB/s for the IQ family.
  A genuine 4× would mean the ISA, not the kernel, is the whole story — and it would be worth 2–3
  weeks to find out.
- Re-learn the expert profile (1–2% expected): the traffic distribution has moved since the current
  `learned.bin` was written.

---

## Credits and licence

Strata is [Niko1221/Strata](https://github.com/Niko1221/Strata), MIT.
The model is [Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next), compressed by ISTA-DASLab.
Nothing here is affiliated with or endorsed by the Strata maintainers; these are one user's measurements.

This repository: MIT (see [LICENSE](LICENSE)).
If a number here is wrong, the per-request CSVs in `results/` are the ground truth — please open an issue.
