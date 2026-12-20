# Baseline benchmark

`VortexBenchmark` (built with `VortexTests`) runs the same analyse → plan →
Rubber Band render → six-variation path as the plugin on a deterministic
synthetic fixture (2 bars, 48 kHz, stereo, 120 BPM, 16 eighth-note slices)
and prints wall-clock timings and estimated audio-buffer memory.

Run it locally after CI builds it:

    cmake --build build --config Release --target VortexBenchmark
    build/Release/VortexBenchmark.exe

## Baseline — 2026-12-20

Measured by the Item 1 PR CI run (`windows-latest`, `-A x64`, Release);
GitHub Actions run `50640677526`. Timings and memory are informational
reference numbers for the RAM (Item 2) and CPU/timer (Item 3) optimisation
items, not asserted tests.

| Metric | Value |
|---|---|
| fixture | 48 kHz, 2 ch, 192,000 frames (4 s, 2 bars @ 120 BPM) |
| detected BPM | 119.900 |
| slices | 16 |
| variations | 6 |
| analysis | 22.5 ms |
| plan | 0.013 ms |
| render (Rubber Band R3) | 483.4 ms |
| variations | 5.5 ms |
| **total pipeline** | **511.5 ms** |
| source buffers | 1.465 MB |
| rendered loop | 1.465 MB |
| six variations | 8.789 MB |
| live buffers (source + loop + variations) | 11.719 MB |
| estimated peak buffers | 11.719 MB |

The dominant costs are the single Rubber Band stretch pass (~95 % of pipeline
time) and the six variation WAVs held in memory (~75 % of live buffer bytes),
followed by the source and rendered-loop buffers.