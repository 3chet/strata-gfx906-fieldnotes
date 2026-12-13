# `STRATA_SPLIT_OVERLAP` on two cards: −11% to −22%, and the 53 → 70 tok/s figure does not transfer

> **Short version.** The overlap is real and it is already in the engine — but it is **off whenever
> `--pipeline-windows` is on** (`generate.cpp:14496` in this tree). So testing it is not "add a knob",
> it is **trade pw2 for pw0 and add handoff overlap**. Measured on the same binary, same env otherwise:
> **decode −11% to −22% on five of five workloads**, prefill −0.3% to −0.7%, probes identical.
>
> **Verdict: closed for 2 cards.** The 53 → 70.1 tok/s in upstream's `MULTI_GPU.md` is a **2× 7900 XTX**
> number on a different engine generation, and PR **#8124**'s +11.35% is **4 cards**, heterogeneous.
> Its own independent CUDA re-test already reported **−3.9% / −2.2% on 2 cards**; this is the same
> result on the hardware the PR was filed for.
> Raw: [`r38`](../results/r38-split-overlap-2arms.csv).

---

## 1. Where the expectation came from

Two documents, both reading as "the split's cost can be erased":

| source | claim | what it actually is |
|---|---|---|
| upstream `docs/MULTI_GPU.md` | `STRATA_SPLIT_OVERLAP=1`: decode **53 → 70.1 tok/s** (single card ~70) | 2× **RX 7900 XTX**, Swift 1.5 IQ3_XXS, 128K. gfx11, wave32, and an engine generation where the split paid a larger host-sync bill |
| PR **#8124** | **+11.35%** with overlap under `--pipeline-windows` | **gfx906 + gfx1030, 4 cards**; all arms on `STRATA_MTP_STAGE0=1`, a switch measured twice here as a **−6.7% / −2.4% / −9.9%** loss |

The PR's own thread contains the control that matters: an independent tester ran 2 vs 4 cards on
CUDA — 4 cards **+6.6% / +8.2%**, **2 cards −3.9% / −2.2%**, and an earlier 2-card round **−3.9%**.
That is the shape of a per-boundary cost: with two cards there is one boundary and nothing to recover;
with four there are three.

## 2. The gate: on this box the knob cannot be added, only swapped

From the 0.1.79 tree:

```c
// engine/src/program/generate.cpp:14496
const bool overlap = overlap_asked && !split_same && o.pipeline_windows == 0 && !cyc_split;
…
std::fprintf(stderr, "strata serve: STRATA_SPLIT_OVERLAP is off beside --pipeline-windows %d "
                     "(that loop overlaps the stages itself); --pipeline-windows 0");
```

`split_same` is false here (26 layers, 13 per card), so the only blocker is `pipeline_windows == 0`.
Therefore **arm B is not "A plus overlap"** — it is "pw0 plus overlap", and the honest question is
whether the handoff overlap beats what pipelining already bought. That is the comparison below, and it
is the one the earlier rejection (0.1.54, pw already off) could not answer.

## 3. Two arms, one binary

Both arms: 0.1.78, 50-entry env, `layer-split 26`, `GPU_PINNED_MIN_XFER_SIZE=1000000`. Only
`--pipeline-windows` and `STRATA_SPLIT_OVERLAP` differ.

| metric | **A** pw2, overlap off | **B** pw0, `SPLIT_OVERLAP=1` | Δ |
|---|---:|---:|---:|
| `easy_long` 900 tok | **96.50** | 74.80 | **−22.5%** |
| `easy_short` 64 tok | **86.30** | 73.00 | **−15.4%** |
| `hard_long` 900 tok | **55.40** | 50.40 | **−9.0%** |
| `hard_short` 64 tok | **57.90** | 53.60 | **−7.4%** |
| opbench 48 tok (median of 3) | **65.0** [65.0, 64.4, 66.4] | 57.9 [55.5, 57.9, 58.6] | **−10.9%** |
| cold prefill 82K | 1045.3 | 1037.6 | −0.7% |
| cold prefill 21.8K | 760.0 | 757.9 | −0.3% |
| four probes | 4/4 | 4/4 | identical text |

**B is slower in every decode metric and flat on prefill** — exactly the pattern of a change that
touches the decode handoff and nothing else.

## 4. Why this is not a cold-start artefact

A ran on a process that had been up since the morning; B started fresh, and "fresh start" is the
usual explanation for a first-round dip here. Three checks close that door:

1. **A was re-measured on a fresh process after rollback** — 82K prefill 1021.2, and the 48-token arm
   reached **65.3** on its second request (first request 58.9, cold). So a fresh process on pw2
   recovers to A's steady state within one request.
2. **B never reaches it**: its best single steady sample is **59.2**, below A's *worst* steady sample
   of **64.4**. Three rounds, no overlap with A's distribution.
3. **Prefill is flat**, which is what a decode-handoff change must look like if the arms are otherwise
   identical.

So the comparison is: 65.0 (warm A) / 65.3 (fresh A) versus 57.9 (B). The loss is 11–12% either way.

## 5. Verdict, and what it rules out

**For a 2-card layer split, do not enable overlap, and do not port PR #8124.** The reason the PR helps
on four cards is that the cost it attacks is **per handoff boundary**; with one boundary, pw2 already
overlaps the two stages more cheaply than publish/wait does.

It also rules out a hypothesis about where the per-window fixed cost lives. [`15`](15-why-decode-stops.md)
models the window as a fixed part plus a per-token part; the fixed part was a candidate for "stage
synchronisation". If it were, overlap should have removed most of it. Instead overlap **added** 10–22%:
the handoff path is extra traffic, not a substitute for the pipelining. Next candidates must not
assume the fixed cost is host-side stage sync — the evidence now points away from it.

## 6. Self-proof and rollback

Because "the knob did nothing" and "the knob was off" produce the same logs, three checks were
recorded before believing the numbers:

| check | observed |
|---|---|
| the env reached the process | `/proc/<pid>/environ` contains `STRATA_SPLIT_OVERLAP=1` |
| the engine took the pw0 path | `/metrics` reports `pipeline_windows: 0` |
| the gate did not fire | count of `off beside --pipeline-windows` lines in the engine log: **0** |

Rollback was verified the same way: config md5 back to its original value, `/metrics` `pw=2`,
48-token arm 65.3, probes 4/4, prefill 82K 1021.2 — all inside A's own spread.
