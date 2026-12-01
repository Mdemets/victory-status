Eight commits at `a493186`: DirectRun stages 2–3, per-frame copyback, shadow policy + card cover, and the two diagnostics

Fork tree `D:\victory-gta6` at `a493186` (previous batch: seven commits at `30f06cb`; this batch adds one, commit 8). Measured on an i9-14900KF / 32 GB / RTX 4070 SUPER, Xbox Series package 1.0.2.1.

## The eight commits

| # | commit | what it does |
|---|---|---|
| 1 | `97e84d1` | DirectRun stage 2: indexed draws, per-record root constants, mesh dispatch runs (10 -> 19 fps) |
| 2 | `ec64f22` | DirectRun stage 3: one staging region per run in one upload buffer per list |
| 3 | `c9d3696` | copyback: land the frame union of declared shader writes once per frame (`VICTORY_COPYBACK_FRAME=1`) |
| 4 | `e0829d1` | startup: log the effective switches and the adapter identity |
| 5 | `0f7b66c` | shadow: buffer classification (UAV/once/read-only) and card coverage from the measured budget (`VICTORY_SHADOW_POLICY`, `VICTORY_CARD_COVER`); input tape hook restored |
| 6 | `1498082` | shadow: promote a written bind by range instead of refusing on a lost ptr_eq race (unblocks `VICTORY_SHADOW_POLICY`) |
| 7 | `30f06cb` | card cover: reserve-then-commit the ledger so concurrent allocators cannot overshoot the line |
| 8 | `a493186` | **new in this batch** — frame line: print the SPLIT breakdown beside preparing (`VICTORY_PREP_SPLIT=1`) |

## The two diagnostics in this batch

**1. The startup switch line (`e0829d1`).** On every launch the host now logs `switches as this process saw them` — the effective value of every `VICTORY_*` switch, `<unset>` when the environment did not deliver it — beside the adapter identity (name, vendor, device), because `D3D12CreateDevice(None)` can silently land on the software adapter and never say so (`host.rs:976-995`).

**2. The SPLIT breakdown (`a493186`).** With `VICTORY_PREP_SPLIT=1`, the frame line prints the submitting thread's split beside `preparing` (`host.rs:10044-10074`): asking the write watch, the title's bytes under flights' writes, the lists' steps (refreshes, copies and fills), snapshots, copies in the card's memory, sending the lists; ahead of those the submission lock, planning steps done on the card, waiting for flights, the heaps' records and the sweep, and waiting for the heaps' records at the end. Without the switch the line is unchanged.

**Why they matter: they ended a night of silent switch failures.** Before the switch line, five experiments were lost to switches that never reached the child process — the run produced numbers and nothing said the flag had arrived as `<unset>`, so a null result looked like a measured negative. Now the log says it in the first seconds. And `preparing` used to be one opaque number (34.4 ms in one measured frame) that swallowed eleven different costs; the split names them, so the next patch aims at the part that actually owns the time instead of the guess that seemed plausible at midnight. Both diagnostics print on lines the A/B matrix (`C:\fleet\ab-matrix.ps1`) already parses — a configuration whose expected flag shows `<unset>` is skipped and said so in the table, never measured.

## Known risks (unchanged from the previous package)

- **find_uav race, `shadow.rs:5737-5740`.** The written-bind promotion path still has a lost-race window: if another thread's bind of the same buffer takes the copy between `find`'s answer and the tables lookup, the ask's entry is taken by range instead of by identity, and a buffer that vanished from the tables entirely logs a warning whose writes are lost. `1498082` turned the old refusal into a promotion, but the window remains — `VICTORY_SHADOW_POLICY=1` stays gated (the matrix refuses it without `-AllowUnsafePolicy`).
- **card ledger, `shadow.rs:549-561`.** `card_room_for`'s reserve-then-commit ledger holds concurrent allocators to the measured budget line with a reservation counted in before the check and given back on refusal; the reservation is an atomic pair, not a lock, so a burst that all reserve and all fail shows on the frame line as refusals with rollbacks beside — conservative, but the per-copy accounting under a race is not yet airtight.

## Not proven

**Not proven: which switch carries which measured gain.** The eight commits landed together and the numbers (10 -> 19 fps at stage 2, ~3 GB private vs 30.8 GB, 40-45 MB copied per frame vs 83-206 MB) were taken tree-wide; per-switch attribution needs the A/B matrix runs, and the diagnostics above exist so those runs cannot silently lie.

---

Full evidence and prior measurements: https://github.com/Mdemets/victory-status (`findings/2026-11-29-world-render.md`), log at `%LOCALAPPDATA%\victory\logs\play-*.log`.

## Update 2026-11-30 10:00 - the upstream fork (VIctory-NVIDIA @ 41adb55) measured against our tree

The fork is 25 commits ahead, with nine performance commits aimed straight at our measured hot spots
(`shadow-refresh-hotpath`, `single-pass-ask-once`, `fault-ask-spin-backoff`, `refused-ask`,
`coalesce-written-page-parts`, `split-write-watch`, `parallel-small-host-copies`, `small-copy-zen2`,
`diagnostics build compiles again`). Built from `upstream/main` in a separate worktree (6m04s) and run
on the same dump, same machine:

```
upstream 41adb55   2.6-3.3 fps (up to 24 fps in bursts), 305-391 ms/frame
                   dropped 1,006 / 1,568 / 2,475 draws per frame  <- visible artifacts
                   private 24.6 GB -> 25.5 GB, climbing ~15 MB/s, RAM free 5.3 GB
our tree           17.2-19.5 fps, 51-58 ms, ~3 GB flat, dropped 1-4
```

**Upstream loses on every axis on this title.** Its 24 fps comes with a third to a half of the draws
dropped, which is what the artifacts are, and it carries the pre-fix memory behaviour because it does
not have our `VICTORY_RELEASE_IDLE_BUFFERS` change: that single commit is the difference between 25 GB
and ~3 GB, now proven in two independent trees.

### Two findings that survive from the fork

- their perf work targets the **watch/ask path**, not card residency - the same place our split line
  pointed after `CARD_COVER` and `SHADOW_POLICY` both regressed (1.6-1.7 fps and 1.2-1.9 fps);
- `41adb55` fixes the diagnostics build we had patched by hand.

So the fork is a **source of ideas to evaluate one at a time**, not a base to adopt, and any comparison
must first port the idle-buffer release or it measures a leak rather than a renderer.


## Update 2026-11-30 16:30 - the frame is now fully accounted for

With `VICTORY_ASSETS_DDS=1` (DDS textures from our own export, 364,271 files / 139.8 GB)
the CPU side halved, and the remaining frame time was attributed by correlating the frame line
against the pipeline queue:

```
refreshes      31-50 ms  ->  17.0-19.5 ms
lists' steps   43-74 ms  ->  23.6-27.7 ms
preparing     100-107 ms ->  51.9-55.3 ms
best frame    636 ms     ->  136.5 ms  (7.3 fps, dropped 1)
```

and the residual, which had never been attributed:

```
frame 575.5 ms   pipelines being made 448   dropped 12
frame 583.4 ms   being made 441             dropped  9
frame 577.0 ms   being made 411             dropped  6
frame 577.1 ms   being made 346             dropped  5
frame 559.7 ms   being made 260             dropped  5
frame 136.5 ms   being made 244             dropped  1
```

**Frame time is monotonic in pipelines-in-flight.** Of a 559 ms frame: 55 ms preparing,
62 ms on the GPU, 14 ms copying back, and the rest waiting on pipeline construction.
For reference, the port's slow-pipeline census was 5,077 hashes with a 1,551 ms median
and a 29 s worst case - about 175 minutes of compilation, paid at runtime instead of at install.

So the next work is not more switches: it is precompiling pipelines (the equivalent of the
fork's `SCARLETT_PIPELINE_BOOK`) and skipping BVH input preparation while ray tracing is off
(`SCARLETT_BVH_INPUT_SKIP`, measured on the fork at +60% fps). Both are switch-gated so they
can be measured alone against the numbers above.


## Update 2026-12-01 - the PS5 package is open

The 201.64 GB PS5 package is a **debug-FIH image** (signature byte 0x05 = 0x00) with an all-zero
passcode; it extracted cleanly with ProsperoPkgTool: **186/186 files, 580.6 GB, zero size mismatches**.
18 RPF9 archives (levels_concat 202.5 GB, shaders 246 MB, textures 0.5 GB), 9 GB of ETPF texture
pools under data/ttdb, and eboot.bin as a SELF with ELF64 x86-64 at 0x1a0.

**Texture pools are readable now.** A PS5 pool is a bare `ETPF` container (version **624**, not the
Xbox's RDS5/634): 912 records parse with our existing `parse_etpf_texture_record`, data begins at
0xC000, and **912 x 32-byte asset hashes** follow the records - a named, hashed asset index, which
is the identity map a baked-data store would need. `C:\fleet\etpf-ps5.diff` adds the path plus an
`export-all` subcommand that writes DDS + `manifest.json`.

**For reference, Rockstar's own PC budgets** (GTA V `settings.xml` + `gameconfig.xml`): 270 MB replay
buffer, **1 GB** max streaming replay, 64 MB file store, TxdStore 38,900, DrawableStore 58,200.
Our port holds **22-25 GB** of host mirrors of comparable data - three orders off the engine's intent,
which makes residency a correctness issue rather than an optimisation.

Still blocked: the RPF9 **TOC keys** (snapshot from openrage-cli is masked), so the 202 GB world and
the 246 MB shader archive are not yet openable via the TOC; carving heuristics remain the fallback.

