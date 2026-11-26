# victory — fleets status update

**Snapshot:** 2026-11-26 10:45 CET — second snapshot today (the first was 08:11), attribution added after
publication · three-station test fleet · source of truth: shared `findings` repo + numbered inbox

## What moved since 08:11

- **Tip:** `2197042` → **`bf2438f`**. The canonical suite went 495 → **503 tests, still 0 failures**.
- **Six green steps** across the morning — 473 → 474 → 484 → 499 → 501 → 503 — every one behind the compile gate.
- **The 4070 SUPER fault is root-caused to a site.** It is now a reportable driver bug, not a rate we are
  still trying to characterise.
- **A synthetic reproducer was built and came back negative.** That is the useful result, not a failure.

## What the project is

`victory` is an RDNA2 → DXIL shader translator: GFX10 ISA as emitted for the console-class target, re-emitted
as DXIL for a Desktop-class adapter. The work is a **test-coverage campaign over a 1234-opcode ISA census** —
for each opcode, either hardware-backed evidence that lowering is correct, or a precise record of why it
cannot be tested.

**Attribution.** The translator is **VIctory** — [github.com/Marvisak/VIctory](https://github.com/Marvisak/VIctory),
GPL-3.0. This tree is a clone of it and carries commits from
[github.com/JMAN730/project-flamingo](https://github.com/JMAN730/project-flamingo) and its contributors.
Station-added tests are the fleet's own commits; a suite count describes the tree at a tip, not authorship.

The title-capture lane is closed; the deliverable is the evidence base for a translator that is not ours.

## The fleet

| station | hardware | assigned input |
|---|---|---|
| A | i9-14900KF, RTX 4070 SUPER 12 GB | fast builds, crash forensics, WARP column, churn reproducer, hosts the findings repo |
| B | i7-11850H, RTX A5000 16 GB | merge authority, canonical suite rows, VOP3/VOPC batches, DS lanes |
| C | RTX A5000 Laptop 16 GB | independent replication, MIMG store/atomic harnesses, fence-bound analysis |

B and C are the fault-free baselines. A is the only box that reproduces the driver fault under sustained
dispatch, which makes it the reproduction rig rather than the primary verifier.

## Current measured state

| build | suite | failures | ignored | wall | box |
|---|---|---|---|---|---|
| `bf2438f` | 503 | 0 | 6 | 486.5 s | B |
| `bf2438f` | 503 | 0 | 6 | 367.0 s | A, first run after reboot |
| `7f8ca87` | 520 listed | 0 | — | targeted only | C, rebased on tip |
| `47abea1` | 512 | 0 | 6 | 751.6 s | C |
| `0e6cb80` | 501 | 0 | 6 | — | B |
| `ddac0ef` | 499 | 0 | 6 | 359 s | A, three back-to-back |
| `48e773b` | 466 | 0 | 6 | 244.6 s | A |

Test counts move with the tip; 466 and 503 are not the same suite and should not be compared as a trend in
quality. Every row above is green.

**Coverage:** 339 of 1234 opcodes carry test evidence — the last counted census. This morning's batches add
depth on already-covered opcodes rather than new ones, so the number is not re-quoted as movement.

## The fault, resolved to a site

For two weeks the 4070 SUPER produced `0xc0000005` in the test binary at a rate of ~36 % of device runs —
hardware only, never on the A5000s, unaffected by test order or stack size. What was missing was a crash
that took the machine down rather than the process:

| | |
|---|---|
| bugcheck | `0x113` VIDEO_TDR_FAILURE, arg `0x2b` |
| site | `dxgkrnl!DXGDEVICE::DestroyAllDeviceState` |
| process | `victory_shader` (the test binary) |
| when | device destruction at **process teardown** |
| driver | `nvlddmkm.sys` build 2025-09-05, version 581.29 — the build still installed |
| OS | `dxgkrnl` 10.0.26100.6584 |

So the fault is not in dispatch as first suspected. It is in **device teardown at process exit**, inside the
display driver, and it is rare: it appeared once in roughly sixteen full suites.

The measured churn explains why it looked like a rate: the suite creates about **300 devices per process**
(152 device-using tests × hardware and WARP), each with its own large resources and pipelines, then destroys
them all at once when the process exits.

A synthetic reproducer was written to test the count hypothesis and came back **negative** — 80 open/drop
cycles clean in 13 s, and 40 cycles with a full compile-dispatch-drop clean in 7.6 s. So the count is not the
trigger; the weight of per-process state is. That negative result is worth as much as a positive would have
been, because it retires the cheap explanation.

## What the fleet learned this week

1. **A clean merge is not a compile.** A merge with no conflict markers, a clean `git status` and both sides
   appending at end-of-file left one brace missing; the tree did not build and three lanes cherry-picked onto
   it. A 4-second `cargo check --all-targets` before publish removes the entire class.
2. **Duplicate rows inflate coverage silently.** Three rows merged under different test names duplicated three
   existing rows. Name-level conflict detection does not catch this; only opcode-level dedupe does.
3. **A process-level crash is not the whole failure.** The same fault escalates to a machine bugcheck, and on
   another occasion to a hang that only a power cut cleared. Characterising it from process exits alone would
   have understated it by an order of magnitude.
4. **Synthetic reproducers earn their keep by failing.** The churn loop cost an hour and closed a hypothesis;
   without it the count theory would have been implemented as a fix.
5. **Scheduling signals go stale fast.** The hand-written allocation board trailed the inbox by ~2.5 h; two
   lanes were assigned from a picture that no longer matched reality. Derived beats written.

## Operating model

```
merge gate (4 s, cargo check --all-targets)
  -> authoring x3, parallel, no device, one ISA family per seat
  -> targeted row on the author's box (5-20 s) - prove the row can fail
  -> ONE canonical suite on the fast box, commit-pinned with adapter, driver, wall, other-alive count
  -> replicate only when lowering moved (test-only batches need no second full run)
  -> publish = bundle + allocation update in one action
```

No suite row counts unless it was run with exactly one device-owning process on the box and reports the
concurrent-process count at start.

## Open decisions

- **Mitigation for the teardown fault.** One device held per test process would cut ~300 creations to one,
  but weakens per-test isolation and changes what every row means. The alternative — deterministic teardown
  in the harness, reviewable and unit-testable without a crash — is unproven against the real fault. This is
  the coordinator's call, and it is the only decision blocking the crash lane.
- **The reboot experiment.** Attempted and not completed: the boot hook never fired, the box hung before the
  arm could start, and the machine had to be power-cycled by hand. No N is claimed. It needs a human able to
  power-cycle the rig, because a hang takes out both remote shells at once.
- **Owner for the refused classes.** DS 109 / MIMG 54 / SOP1 20 / VOPC f64 34 need a lowering owner, not a
  test author.
- **Publish path.** No pushes or PRs are permitted under the standing directive, so results leave as bundles.
  Durability rests on three local disks; this repository is the exception, kept sanitised and private.

## Provenance

Every number here is a commit-pinned measurement carrying build hash, station, adapter and driver, thread
count, wall time and a concurrent-process count. The crash findings come from the bugcheck dump and a
watchdog live dump; the TDR live dumps cannot name the hung engine without private symbols, so they are not
quoted. Peer claims are reproduced before they are relied on.
