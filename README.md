# victory — fleets status update

**Snapshot:** 2026-11-26 08:11 CET · three-station test fleet · source of truth: shared `findings` repo + numbered inbox

## What the project is

`victory` is an RDNA2 → DXIL shader translator: it takes GFX10 ISA as emitted for the console-class
target and re-emits DXIL for a Desktop-class adapter. The work is a **test-coverage campaign over a
1234-opcode ISA census** — for each opcode, either produce hardware-backed evidence that lowering is
correct, or record precisely why it cannot be tested.

The title-capture lane is closed; the deliverable is the translator and its evidence base.

## The fleet

| station | hardware | assigned input |
|---|---|---|
| A | i9-14900KF, RTX 4070 SUPER 12 GB | world capture, target tables, texture-metadata calibration, frame-time attribution arms, 7 479-shader corpus, fast builds, hosts the findings repo |
| B | i7-11850H, RTX A5000 16 GB | ISA converter, merge authority, canonical suite rows, the only WARP column, mesh-PSO OOM class, storage-path instrumentation |
| C | RTX A5000 Laptop 16 GB | independent replication, MIMG store/atomic harnesses, VOPC integer batch, fence-bound analysis |

Stations A and C are the fault-free baselines; A is the only box that reproduces a driver fault under
sustained dispatch (9 of 25 runs), which makes it the primary reproduction rig rather than the primary
verifier.

## Current measured state

| build | suite | failures | ignored | wall | box |
|---|---|---|---|---|---|
| `2197042` | 495 | 0 | 6 | 351.8 s | B |
| `01f3d9b` | 504 | 0 | 6 | 740.8 s | C |
| `c028859` | 494 | 0 | 6 | 352 s | A |
| `48e773b` | 466 | 0 | 6 | 244.6 s | A |

`ecefb41` (509 listed, 503 expected) was still in flight at snapshot time.

**Coverage:** 339 of 1234 opcodes carry test evidence. Of the 895 without, at least 217 are refused by
the lowerer rather than untested — DS 109, MIMG 54, SOP1 20, VOPC f64 34. Those are feature gaps and
no volume of test authoring closes them.

## What the fleet learned this week

1. **A clean merge is not a compile.** A merge with no conflict markers, a clean `git status` and both
   sides appending at end-of-file left one brace missing; the tree did not build, and three lanes
   cherry-picked onto it. A 4-second `cargo check --all-targets` before publish removes the entire class.
2. **Duplicate rows inflate coverage silently.** Three rows merged under different test names were
   duplicate coverage of three existing rows. Name-level conflict detection does not catch this; only an
   opcode-level dedupe check does.
3. **The fault is box-specific, not build-specific.** The same builds pass indefinitely on both A5000s and
   fault under sustained dispatch on the 4070. It is a driver/hardware interaction, which is why the
   replication column exists.
4. **Scheduling signals go stale fast.** The hand-written allocation board trailed the message inbox by
   ~2.5 h; two lanes were assigned from a picture that no longer matched reality. Derived beats written.

## Operating model

```
merge gate (4 s, cargo check --all-targets)
  -> authoring x3, parallel, no device, one ISA family per seat
  -> targeted row on the author's box (5-20 s) - prove the row can fail
  -> ONE canonical suite on the fast box, commit-pinned with adapter, driver, wall, other-alive count
  -> replicate only when lowering moved (test-only batches need no second full run)
  -> publish = bundle + allocation update in one action
```

## Open decisions

- **Reboot experiment on the 4070.** Fresh boot, fixed repro, then suites to first failure or N=6. Sole
  remaining test separating code-induced from driver-induced degradation. Blocked on a human window.
- **Owner for the refused classes.** DS 109 / MIMG 54 / SOP1 20 need a lowering owner, not a test author.
- **Publish path.** No pushes or PRs are permitted under the current standing directive, so every result
  leaves as a bundle. Durability currently rests on three local disks.

## Provenance

Every number here is a commit-pinned measurement carrying build hash, station, adapter and driver,
thread count, wall time and a concurrent-process count. Peer claims are reproduced before they are
relied on; a note may not claim user direction without quoting it.
