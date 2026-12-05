# Reading and judging the numbers

Two loops, both in the kit.

## Units: the module's own functions

`benches/units.rs` (gungraun) runs each unit under callgrind with Luau embedded and reports instructions,
memory accesses and estimated cycles per call. Setup is not counted; return the Lua state so its drop is not
counted either. Bench the module's functions through its export table, and add a floor that isolates the
wrapped crate (simd_json's `parse_only` parses into `serde::de::IgnoredAny`): the gap between the floor and the
unit is the module's own conversion, where the work usually is (72% of simd_json's queue decode).

`kit units -- --save-baseline=before`, change, `kit units -- --baseline=before`. Counts repeat to within about
0.1%, so a 1% change is real. gungraun keeps baselines in the kit's cache volume, not in the repository.

## The module in neoc

- `kit bench` times every operation in `bench/bench.lua` under neoc and under OpenResty's LuaJIT with each
  `[[reference]]`, in rotated trials pinned to one CPU with a memory cap. The ratio is neoc's time over the
  reference's; a gated operation fails over `max_ratio`. Use references as published: OpenResty's bundled
  libraries (`kind = "openresty"`) or pinned plain Lua (`kind = "lua"`), never something the kit has to build.
- `kit profile OP --side neoc` runs the shipped library in neoc under callgrind and reports instructions per
  call, total and per function (N calls minus none, so start-up cancels). `--save-baseline`/`--baseline`
  compare totals and the functions that moved. `--side REFERENCE` profiles the OpenResty side; `--perf` adds
  sampled stacks and a flamegraph (`--privileged`).

## Judging

- Decide on instruction counts; they do not depend on the machine. Wall-clock ratios on Docker Desktop vary
  by several percent between runs, so an operation at parity flips around 1.0 there; the gate that counts is
  the Linux run.
- Report before and after for every unit and touched operation, and name the functions that moved.
- An increase needs a reason (a new check, a correctness fix). Otherwise the change is not done.
- Functions inside neoc show as addresses (`0x… [neoc]`) because neoc is stripped; they are the Luau VM and
  table code the module calls into. Fewer of them per value is the usual win.
