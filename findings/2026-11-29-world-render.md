## Findings: `victory-fleet-p12` renders the world at 3.6 fps with 30.8 GB private

Measured on MDMA (i9-14900KF, 32 GB, RTX 4070 SUPER), dump `XBOX GAME`, package 1.0.2.1.

### Frame budget (the runtime's own per-frame counters)

```
3.6 fps, 280.5 ms/frame
  card: nothing of ours queued 226.6 ms (card ~18% busy by this count)
  preparing per frame: 33.4 ms in submissions, 9.8 ms asking the write watch
  copies 12.2 ms / 43.8 MB; textures 1.5 ms / 34.7 MB
  new host lists for the title's lists left open per frame: 204.2, closed at once
  passes over copies in the card's memory: 130 hash passes over 232 pieces
```

### Memory

`peak private 30.8 GB of 32 GB` -> paging; working set peaks 25.5 GB, plateaus ~24 GB after 75 s.
No unbounded leak: it reaches a working set 3.8x too high.

### Pipelines (the other half of the cost)

`slow-pipelines.txt`: **5,077** entries, median **1,551 ms**, p90 5,106 ms, max 29,602 ms, total **188 min**.
`early-pipelines.txt` has **2,672** entries, so **4,637 slow pipelines are not in the early list** (175 min of work paid inside frames).

### Not the cause (eliminated)

- not WARP: `D3D12.X device version=0x20004`, RTX 4070 SUPER, Streamline bound
- not fence waits: 12.34 cores busy measured over 8 s while the card idled
- not a leak: the curve plateaus at ~24 GB

### Suggested fixes, by measured leverage

1. **Pool the per-frame lists** - 204 created and closed per frame. Reset and reuse.
2. **Cache the copy hash map** - 130 passes over 232 pieces per frame for data that does not change.
3. **Generate the early list from `slow-pipelines.txt`** - 4,637 hashes, 175 min once at load instead of 1.5 s stalls in frames.

### Where the log is

`%LOCALAPPDATA%\victory\logs\play-*.log` (a redirected `fleet-run.log` stays empty), plus `Cache Dir\pipelines\slow-pipelines.txt`.

Baseline to compare against: `7185d67` rebuilt clean (6.55 MB) is staged beside the p12 binary for A/B on the same save.

## Update 2026-11-29 17:15 - the copy path is the bottleneck, not the lists

Same machine, same dump, p12 build, `VICTORY_FRESH_OPEN=1` attempted:

```
0.9 fps, 1145.2 ms/frame (344.4 preparing: copies 70.0 ms 468.9 MB, textures 1.1 ms 20.1 MB; 67.9 on the GPU)
3.4 fps,  290.7 ms/frame ( 73.9 preparing: copies 39.9 ms 170.0 MB, textures 5.4 ms 137.5 MB)
new host lists left open per frame: 194.2, 0.0 resets found them open -> still closed at once
title buffer copies recorded per frame: **1**, of ~170 MB
```

**One copy per frame, ~170 MB, repeated.** Not range-level churn: a single large copy.
That is the measured cause of the 25 GB plateau and of the 39.9-70 ms of preparation per frame.

### Two switches are strict and unproven

- `join_copies()` (`host.rs:3943`) is on **only** when `VICTORY_JOIN_COPIES == "1"` exactly.
- `fresh_open()` (`host.rs:1314`) defaults on, but the counter shows lists still created and closed (194.2, 0.0 kept).

Neither effect can be attributed until the child process is shown to have seen the variable: run `echo %VICTORY_JOIN_COPIES% %VICTORY_FRESH_OPEN%` in the same console before launching.

### A/B against the clean tree (7185d67, rebuilt)

| | clean 7185d67 | p12 |
|---|---|---|
| fps | 645 -> 451 | 3.4-3.6 |
| ms/frame | 1.6-2.2 | 280.5-290.7 |
| card idle | 0.7 ms | 226.6 ms |
| draws/frame | **13** (down to 6) | 958-7,100 |
| frames | black | renders |

The clean tree is fast because it draws almost nothing. **p12 is the only build that draws**, so it is the tree to improve; the clean tree is not a usable baseline.

### Where the next patch belongs

`HostList::defer_gpu_write` (`host.rs:3966`) and `declared_writes` (`host.rs:3974`) already compute which ranges a copy changed.
A 170 MB whole-buffer copy per frame is exactly what that machinery exists to avoid. Log the copy's (destination, source, length) once, and the patch writes itself.


## Update 2026-11-29 20:50 - DirectRun stage 1: world fps 2.5 -> 10.3-11.4, GPU now 41-58 ms

First structural win, measured on the real title (RTX 4070 SUPER, 32 GB, 600 s capped runs):

```
before  DirectRun:  2.5-3.5 fps, 290-406 ms/frame, GPU  0-5 ms, copies 83-206 MB
after   DirectRun: 10.3-11.4 fps,  88-97 ms/frame, GPU 41.6-58.2 ms, copies 40-45 MB
draws/frame: 5,551-6,594 (unchanged - no work lost)
preparing 27.7-29.7 ms (copies 8.6-9.6 ms, textures ~1 ms), copying back 7.1-7.6 ms
```

The card went from idle to carrying half the frame. 3-4x, from one patch:
`VICTORY_DIRECT_RUN=1` groups consecutive draws whose host state did not change, binds once, and
replays the run with one `ExecuteIndirect` (patch: `directrun-stage1.patch`, 766 lines, 4 files;
default path unchanged without the switch).

### Working configuration so far

```
VICTORY_DIRECT_RUN=1              draw grouping            (this update)
VICTORY_RELEASE_IDLE_BUFFERS=1    memory 30.8 GB -> ~3 GB
VICTORY_GPU_TIMING=1 + VICTORY_D3D12_DRED=1   real card timestamps
cargo build --profile diag --features diagnostics   (timestamps compiled in)
```

### What is left, by measured size

| segment | ms of a 97 ms frame |
|---|---|
GPU | 41.6-58.2 |
preparing (copies 8.6-9.6, textures ~1) | 27.7-29.7 |
copying back | 7.1-7.6 |

Stage 2 in progress: admit indexed draws, root-constant-only changes, and mesh dispatches to the
same grouping, each behind a citation of the join-test condition that rejects it today.

### Correction to earlier entries

The claim that the GPU was unused was wrong twice over: first the `0.0 on the GPU` figure came from a
CPU wait (the timestamp path is `#[cfg(feature = "diagnostics")]` and needs `VICTORY_D3D12_DRED=1`),
and second the draws were reaching the card all along (`drawn == draws`). The real problem was always
the CPU translating 43-50 us per draw - which DirectRun cuts to ~11 us.


## Update 2026-11-29 21:40 - DirectRun stage 2: world 17.2-19.5 fps, 51-58 ms/frame

```
original build   2.5-3.5 fps, 290-406 ms/frame, dropped 19-80/frame
stage 1         10.3-11.4 fps,  88-97 ms/frame
stage 2         17.2-19.5 fps,  51-58 ms/frame, dropped 1-4/frame
```

About **7x** the original frame rate from two patches, with the draw volume unchanged (4.7-6.6k/frame).

Stage 2 removed the three join-test rejections that stage 1 kept:

- indexed draws: index changes are counted apart from other rebinds (`State.indexes`), so a run continues when the
  `OTHERS` delta equals the index delta, and each record carries its own `IndexView`;
- root-constant-only changes: records now carry per-record root arguments instead of inheriting the seed draw's;
- mesh dispatches: they now seed and join runs; before, arriving through `title_call()` they **flushed every draw
  run they came between** - which is why stage 1 left ~11 us/draw on the table.

The counters show the mechanism: **21,104 groups asked per frame** and **4,876 indirect executions per frame**,
against a handful of runs in stage 1.

### Frame budget now

preparing 42-50 ms of a 51-58 ms frame (copies 12.8-16.7 ms / 40-44 MB, textures 1.2-2.2 ms), copying back
8.0-8.7 ms. **Preparing is now the largest measured slice** and the next target.

### Open, honest items

- `on the GPU` reads 0.0-0.7 ms again in these frames while fps is 19: the timestamp figure is unreliable at this
  frame length and is not used to claim GPU time until it reads consistently;
- descriptor-slot fix from the fork (`d7c2d8a`) is now nearly moot (`dropped 1`), so it drops in priority;
- input replay from the fork (`1082df3`) is the next productivity win: unattended world runs.

