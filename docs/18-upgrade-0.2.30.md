# v0.2.30 / engine 0.1.79: the upgrade is +6–8% decode, and prefill did not move (2026-12-13)

> **Short version.** v0.2.29 → **v0.2.30**, engine 0.1.78 → **0.1.79**, rebuilt from upstream with the
> same 247-file graft and the same P18 patch set, **same config byte for byte**. Decode on a 900-token
> budget: median **74.40 → 78.79 / 80.74** (+5.9% / +8.5%), mean **74.43 → 77.69 / 79.60**. Cold prefill
> at 82K: **1025.4 → 1025.6** — flat to four digits. Needle and the four probes unchanged.
> Raw: [`r40`](../results/r40-v230-aba.csv).
>
> Two things worth taking from this page: the upgrade is **not** where the remaining decode is
> (prefill is identical, and the per-window fixed cost in [`15`](15-why-decode-stops.md) is untouched),
> and the rebuild is **verifiable** — every `engine/` blob was compared against the upstream tag, not
> just "it compiled".

---

## 1. What upstream shipped, and what it means here

| | v0.2.29 | v0.2.30 |
|---|---|---|
| tags | 2026-12-08 | **2026-12-12 19:29 UTC** |
| tag == `main` HEAD | yes | yes (the branch was 156 commits ahead on 12-09, then caught up) |
| diff | — | **181 commits / 300 files** |
| official gfx906 engine bundle | **none** | **none** |

The release note says it plainly: **the other engine families are carried over unchanged**. What
0.2.30 sells is the q4-lite / Qwen4 routing work and the packaging for **rdna2 / rdna3 / rx6000 /
rx7900 / rx9070 / halo** — none of which is a gfx906 target, and none of which is the path this pack
runs.

Inside the 181 commits, the only touches that reach HIP at all are three:

| commit | what | why it does not apply here |
|---|---|---|
| `5173db09` | `--kv-grow` startup race | we do not use `--kv-grow`; the `pool_grow` path is not taken |
| `6bd3ed37` | q4-lite HIP optimisation | q4-lite engine, not the IQ3_S path |
| `9c872600` | gfx11/12 WMMA | gfx906 has no WMMA |

`prefill.cpp` and `generate.cpp` — the two files that decide every number on this page — are **not
touched** in `v0.2.29...v0.2.30`. That gives a testable prediction: a faithful rebuild should
reproduce prefill exactly and move decode only by draft-acceptance noise.

§3 is that prediction, measured.

## 2. Rebuilding the tree when the archive will not download

Both "normal" routes failed, and the failures are reproducible, so they are worth recording:

| route | what happened |
|---|---|
| `codeload…/tar.gz/refs/tags/v0.2.30` | truncated at **4.4–6.8 MB** on every attempt (expected ~54 MB); no resume support |
| `compare/v0.2.29...v0.2.30` with `Accept: …v3.diff` | server truncates the diff at **37,168 lines** |
| `compare` in 4 slices | same truncation on the larger slices |

What worked, in order:

1. **Slice the 119 commits that separate the local baseline from the tag into 10-commit slices** and
   pull `compare/A...B` per slice; each slice is small enough to arrive complete. Verify with
   `git apply --check` before applying — a truncated diff fails there, not halfway through.
2. **Sha endpoints skip a commit.** Slicing by commit list and then taking `A...B` at slice boundaries
   silently omits the commit *at* the boundary (`07b8fab2...3b51d05b` had to be pulled on its own).
   Symptom: the next slice fails to apply. Fix: `compare <last-applied-sha>...<next-sha>`.
3. **Later slices conflict on `app/`** — files this build never compiles (agent host, TUI). Apply them
   with `--include='engine/*'` and let the rest go.
4. **Then verify the tree, per file, against the tag.** `git/trees?recursive=1` on the tag gives the
   expected blob sha for every path; compare with `git ls-tree -r HEAD engine/`:

```
upstream engine blobs : 2983
local engine blobs    : 2983
only upstream / only local : 0 / 0
blob sha differing         : 0
```

**This is the step that makes the numbers trustworthy.** "It compiles" is satisfied by a tree that is
missing one upstream commit; a blob-by-blob comparison is not.

## 3. PRE / POST, same config, same env, only the binary differs

Both arms: `--pipeline-windows 2`, `layer-split 26`, the 50-entry env of
[`21`](21-production-config-0.1.79.md) — including the pin key of [`20`](20-pinned-min-xfer.md).
Config md5 identical before and after (`dc8b12cf…`). Only `strata` changed (`57c3aacb` → `eb33754c`).

| metric | PRE 0.1.78 | POST 0.1.79 run 1 | POST 0.1.79 run 2 (no restart) |
|---|---:|---:|---:|
| cold prefill, 82K (tok/s) | 1027.8 / 1023.0 | 1014.7 / 1025.6 | 1036.1 |
| **cold prefill median** | **1025.4** | — | **1025.6** |
| decode 900 tok, median | **74.40** | **80.74** | **78.79** |
| decode 900 tok, mean | **74.43** | 79.60 | 77.69 |
| decode 900 tok, min / max | 65.38 / 79.97 | 69.59 / 84.39 | 67.06 / 83.88 |
| needle (82K, answer must be exact) | — | ✅ hit | — |
| four probes | — | 4/4 | — |
| start → ready (warmup) | 100 s, 115 s | **95 s** | — |

**Read the conservative pair.** PRE median 74.40 against the *worse* POST median 78.79 is **+5.9%**;
against 80.74 it is **+8.5%**. The mean moves +4.4% / +7.0%. The spread inside an arm (65–84) is
draft-acceptance, not version, so quoting the best round would be dishonest: **+6%, ±2**.

Prefill at four-digit agreement is the useful part: it says the tree really is 0.2.30 and not a
half-applied approximation of it, and it says 0.2.30 has nothing for the prompt path.

## 4. What was carried over, and had to be re-merged by hand

| piece | size | how it went |
|---|---|---|
| graft (local gfx906 changes + vendored llama headers) | **247 files** | 225 written new, 18 taken as-is because upstream had not moved, **4 three-way merged with 0 conflicts**; 0 conflict markers left |
| P18 six-way H16 float4 | **5 files** (`gemm.hpp`, `kernels.hpp`, `gemm.cu`, `kernels.cu`, `prefill.cpp`) | applied clean, 0 conflicts |
| gfx906 compile fixes | 6 places (`verify.cpp` ×31 guards, `session.cpp` ×2, `kv_fp8.hpp` `always_inline`, `strata_hip.h` ×3 symbols) | **no change needed** on 0.2.30 |

The graft's merge base is the previous release tree, so a release that renames or restructures a hot
file shows up as a conflict rather than as a silent behavioural change. 0.2.30 restructured none of
the files we patch — which is the other half of why the prefill number is identical.

## 5. What this page does not establish

- **The 0.2.30 feature set is not priced.** q4-lite routing, the ECAP / `DEFER_CPU` expert placement
  work and `qsa_select` are all in this release and all **off** in this config. They are separate
  experiments; the routing ones need the q4-lite engine, which is not what runs here.
- **`STRATA_SPLIT_OVERLAP` is still gated off** beside `--pipeline-windows` in 0.1.79
  (`generate.cpp:14496`). It was measured the only way it can be measured — see [`19`](19-split-overlap-2cards.md).
- **One restart per arm.** The +5.9% is one median against another median from the same harness, not
  a confidence interval. If it matters, the cheap check is to roll the binary back and re-run the
  900-token arm.

## 6. Rollback

The previous binary is kept beside the new one (`strata.bak-prod-57c3aacb…`), so rollback is stop →
copy → start, with the config untouched. The 0.2.30 run also produced its own expert-profile file
name (`…-148.bin`), so a rollback does not inherit a profile written by a different engine.
