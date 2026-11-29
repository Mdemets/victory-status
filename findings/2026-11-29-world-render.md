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

