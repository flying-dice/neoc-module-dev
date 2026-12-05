---
name: neoc-module-dev
description: Build, specify and tune a neoc native module, a vnd crate shipped as a library neoc loads with require. Use when creating or changing a neoc-vnd-* module, writing its Gherkin features, or making it faster with unit benches, the kit bench against OpenResty, profiles and baselines.
---

# Work on a neoc native module

A vnd module puts a Luau API on an existing Rust crate (simd-json, toml, …). It ships as a shared library,
`neoc-<name>.so` (`.dylib` on macOS), that `neoc` finds on `LUA_CPATH` and loads with `require("<name>")`
once the script is granted `<name>`. Nothing is linked into neoc. The reference implementation is
`neoc-vnd-simd-json`: copy its layout before inventing one.

## Use the module kit for every check

The neoc module kit image holds neoc, OpenResty (the performance baseline), a Rust toolchain, valgrind,
perf and gungraun. Run it from the repository root; it builds what it tests, and reports go to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache neoc-module-kit "$@"; }
kit spec                  # the features against the built release library (benches first)
kit spec --no-bench       # the behaviour features only
kit bench                 # paired timing against each OpenResty reference, pinned to one CPU
kit units -- --save-baseline=NAME | --baseline=NAME   # gungraun unit benches, instructions per call
kit profile OP [--save-baseline NAME | --baseline NAME] [--side neoc] [--perf]   # per-function cost
kit neoc run ...          # neoc with the built module on LUA_CPATH; also luajit, resty, sh
```

Add `--privileged` for `profile --perf`. Test only through the kit: the spec and bench treat the built
library as a black box, in the same container, with the image's neoc.

## Change a module

1. **Say it first.** Add or change the scenario in `features/` that describes the behaviour, from the module
   developer's side. Run `kit spec --no-bench` and see it fail. [How to write the features](references/spec.md)
2. **Record the baseline** before touching code: `kit units -- --save-baseline=before`, and for every
   operation the change touches, `kit profile OP --side neoc --save-baseline before`.
3. **Make the change.** Keep the module's conventions. [Module layout and conventions](references/module.md)
4. **Check it.** `kit spec`, `kit units -- --baseline=before`, `kit profile OP --side neoc --baseline before`.
5. **Report the numbers** with the change: each unit's and operation's instructions per call before and
   after, the functions that moved, and the bench ratios. [Reading and judging the numbers](references/performance.md)

A change is not done while a scenario fails, a unit or operation costs more instructions than its baseline
without a stated reason, or a gated bench ratio is over its `max_ratio` on Linux.
