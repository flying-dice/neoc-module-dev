---
name: neoc-module-dev
description: Build, specify, test and tune a neoc native module, a vnd crate shipped as a library neoc loads with require. Use when creating or changing a neoc-vnd-* module, writing its Gherkin features, wiring its CI or release, or making it faster with unit benches, the kit bench against OpenResty, profiles, coverage gates and baselines.
---

# Work on a neoc native module

A vnd module puts a Luau API on an existing Rust crate (simd-json, toml, …). It ships as a shared library,
`neoc-<name>.so` (`.dylib` on macOS), that `neoc` finds on `LUA_CPATH` and loads with `require("<name>")` once the
script is granted `<name>`. Nothing is linked into neoc. The reference implementation is
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json): copy its layout before inventing one.

## Pin one NeoC version

The module kit image, the `neoc-module` dependency and NeoC's reusable workflows name the same NeoC version: a release
(`0.2.0`: image `:0.2.0`, `neoc-module` at `tag = "v0.2.0"`, workflows `@v0.2.0` with `neoc: 0.2.0`) or edge (image
`:edge`, `neoc-module` at a develop `rev`, workflows `@develop` with `neoc: edge`). The kit refuses a mismatch and
names the fix; `kit doctor` checks without building. [CI, release and pins](references/ci.md)

## Use the module kit for every check

`ghcr.io/flying-dice/neoc-module-kit:<neoc>` holds that NeoC's neoc, OpenResty (the performance baseline), the Rust
toolchain, valgrind, perf, gungraun and cargo-llvm-cov. Run it from the repository root; it builds what it tests and
writes reports to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache ghcr.io/flying-dice/neoc-module-kit:edge "$@"; }
kit doctor                      # the module's pins against this kit, nothing built
kit spec                        # bench, then the features against the built release library
kit spec --no-bench             # the features only
kit spec --coverage --no-bench  # feature coverage gate: 100% of src/ lines, black box
kit coverage-units              # unit coverage gate: 100% of src/ lines, white box
kit units -- --save-baseline=NAME | --baseline=NAME             # gungraun unit benches, instructions per call
kit profile OP --side neoc [--save-baseline NAME | --baseline NAME] [--perf]   # per-function cost in neoc
kit bench                       # paired timing against each OpenResty reference only
kit neoc run ...                # neoc with the built module on LUA_CPATH; also luajit, resty, sh
```

`--perf` needs `--privileged`. Test only through the kit: the spec, bench and feature coverage treat the built library
as a black box, in the same container, with the image's neoc.

## Change a module

1. **Say it first.** Add or change the user story or scenario in `features/` that describes the behaviour, from the
   module developer's side. Run `kit spec --no-bench` and see it fail. [Writing the features](references/spec.md)
2. **Record baselines** before touching code: `kit units -- --save-baseline=before`, and for each operation the change
   touches `kit profile OP --side neoc --save-baseline before`.
3. **Make the change**, keeping the module's conventions. [Layout and conventions](references/module.md)
4. **Check it:** `kit spec`, `kit spec --coverage --no-bench`, `kit coverage-units`,
   `kit units -- --baseline=before`, `kit profile OP --side neoc --baseline before`.
5. **Report the numbers** with the change: each unit's and operation's instructions per call before and after, the
   functions that moved, the bench ratios and both coverage figures. [Performance](references/performance.md),
   [Coverage](references/coverage.md)

A change is not done while a scenario fails, either coverage gate is under 100% of lines, a unit or operation costs
more instructions than its baseline without a stated reason, a gated bench ratio is over its `max_ratio` on Linux CI
(a ratio over `warn_ratio` passes, but say why in the change),
or the declarations are not the ones the schema generates.

## Keep this skill current

This skill is the shared memory of how modules are built. When a piece of work changes a process (a kit command, a
workflow input, a convention, a gate) or turns up something the next agent should know (a pitfall, a measured cost, a
fix that took a while to find), update the skill in the same piece of work:

1. Edit it in [flying-dice/neoc-module-dev-skill](https://github.com/flying-dice/neoc-module-dev-skill), never inside a module's
   `.agents/skills/neoc-module-dev` submodule.
2. Keep it to what has been run: every command must work in the published kit, and every number must come from a
   measurement.
3. Push to `main`, then bump the submodule in the module repository you are working in
   (`git submodule update --remote .agents/skills/neoc-module-dev`) and commit the new pin with your change.
