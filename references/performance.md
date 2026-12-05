# Performance

Two loops, both in the kit, both comparing against a saved baseline.

## Units: the module's own functions

`benches/units.rs` (gungraun, `harness = false`, dev-dependency at the kit's runner version) runs each unit under
callgrind with Luau embedded and reports instructions, memory accesses and estimated cycles per call. Build the Lua
state and inputs in a `setup` (not counted) and return the state so its drop is not counted either. Bench the module
through its export table, and add a floor that isolates the wrapped crate (simd_json's `parse_only` parses into
`serde::de::IgnoredAny`): the gap between floor and unit is the module's own conversion, where the work usually is
(72% of simd_json's 96-job decode).

`kit units -- --save-baseline=before`, change, `kit units -- --baseline=before`. Counts repeat to within about 0.1%,
so a 1% change is real. Baselines live in the kit's cache volume.

## The module in neoc

- `kit bench` times every operation in `bench/bench.lua` under neoc and under OpenResty's LuaJIT with each
  `[[reference]]`, in rotated trials pinned to one CPU with a memory cap. The ratio is neoc's time over the
  reference's. A gated operation fails over `max_ratio` (1.5: more than 50% slower), on a different result, or when it
  raises, and passes with a `WARN` result (a GitHub annotation in CI) over `warn_ratio` (1.1: more than 10% slower).
  Set both in `[bench]` of `bench/kit.toml`. Ratios vary by runner: simd_json ran at 0.70–0.89× on GitHub's x86-64
  runners (AVX2) and up to 1.09× on its arm64 runners, so read a warning against the runner it came from. Use references as published, never built: `kind = "openresty"` for libraries OpenResty ships (cjson) and
  `kind = "lua"` for a pinned git revision of plain Lua. Name the adapter per side in `bench.lua`
  (`if jit then … else … end`), and never name the script after the module (a local file shadows the library).
- `kit profile OP --side neoc` runs the shipped library in neoc under callgrind: instructions per call (N calls minus
  none, so start-up cancels), total and per function. `--save-baseline`/`--baseline` compare totals and list the
  functions that moved. `--side REFERENCE` profiles the OpenResty side; `--perf` (with `--privileged`) adds sampled
  stacks and a flamegraph.

## Judging

- Decide on instruction counts; they do not depend on the machine. Wall-clock ratios on Docker Desktop vary by several
  percent between runs; the gate that counts is Linux CI.
- Report before and after for every unit and touched operation, and name the functions that moved. A function whose
  count jumps while the total does not was only un-inlined.
- An increase needs a reason (a new check, a correctness fix, a measured trade such as mlua-ir's per-call cost for
  generated declarations). Otherwise the change is not done.
- Functions inside neoc show as addresses (`0x… [neoc]`) because neoc is stripped: they are the Luau VM and table code
  the module calls into. Fewer of them per value is the usual win.
- Know what the reference is: a baseline only means something if people use it. Check before trusting a ratio.
