---
name: neoc-module-dev
description: Build, specify, test and tune a neoc native module, a vnd crate shipped as a library neoc loads with require. Use when creating or changing a neoc-vnd-* module, writing its Gherkin features, wiring its CI or release, or making it faster with unit benches, the kit bench against OpenResty, profiles, coverage gates and baselines.
---

# Work on a neoc native module

A vnd module puts a Luau API on an existing Rust crate (simd-json, toml, …). It ships as a shared library,
`neoc-<name>.so` (`.dylib` on macOS), that `neoc` finds on `LUA_CPATH` and loads with `require("<name>")` once the
script is granted `<name>`. Nothing is linked into neoc. A new module starts from
[flying-dice/neoc-module-template](https://github.com/flying-dice/neoc-module-template), made from the reference module
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json); its README says which files to rewrite and which
to keep. Never invent a layout.

## Keep only what is the module's own

Modules are many and anyone may write one, so everything they share comes from NeoC at the module's NeoC version, and
a repository keeps only its API, its code, its stories and steps, its workloads and its README:

- `neoc-module`: mlua and mlua-ir (`use neoc_module::{mlua, mlua_ir}`), `neoc_module::module!` (the entry, the ABI
  symbol, `schema()` and the declarations and doc-example tests), `MAX_DEPTH`, the array marker, the serde bridge and
  the test helpers. [Layout and API](references/module.md)
- `neoc-module-spec`: the cucumber World, the kit contract, the generic steps and the require, types and performance
  features. [Writing the features](references/spec.md); writing Gherkin in general, from the user stories and
  acceptance criteria an `fd-plan` vault holds, is the fd-build skill, which every module carries beside this one.
- The module kit image and NeoC's reusable CI and release workflows. [CI, release and pins](references/ci.md)

`kit doctor --strict`, the first job of CI, refuses a repository that copies any of it (a direct mlua or mlua-ir
dependency, a hand-written `luaopen_`, a standard feature, the kit's harness, …) or leaves out a template file (the
features, spec, unit benches, kit.toml, generated declarations, both workflows, both skill submodules, the licences), and
names the rule and the fix. When a module needs something every module would want, add it to NeoC (a step, a helper,
a workflow input), not to the module. [The DRY rules](references/ci.md#dry-rules)

## Pin one NeoC version

The module kit image, the `neoc-module` and `neoc-module-spec` dependencies and NeoC's reusable workflows name the
same NeoC version: a release (`0.2.0`: image `:0.2.0`, both crates at `tag = "v0.2.0"`, workflows `@v0.2.0` with
`neoc: 0.2.0`) or edge (image `:edge`, both crates at a develop `rev`, CI `@develop` with `neoc: edge`). `release.yml`
always names a release. The kit refuses a mismatch and names the fix. [CI, release and pins](references/ci.md)

## Use the module kit for every check

`ghcr.io/flying-dice/neoc-module-kit:<neoc>` holds that NeoC's neoc, OpenResty (the performance baseline), the Rust
toolchain, valgrind, perf, gungraun and cargo-llvm-cov. Run it from the repository root; it builds what it tests and
writes reports to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache ghcr.io/flying-dice/neoc-module-kit:edge "$@"; }
kit doctor --strict             # the pins and the DRY rules, as CI checks them; nothing built
kit spec                        # bench, then the features against the built release library
kit spec --no-bench             # the features only
kit spec --coverage --no-bench  # feature coverage gate: 100% of src/ lines, black box
kit coverage-units              # unit coverage gate: 100% of src/ lines, white box
kit lint                        # rustfmt's default style and clippy -D warnings, on every target
kit units -- --save-baseline=NAME | --baseline=NAME             # gungraun unit benches, instructions per call
kit profile OP --side neoc [--save-baseline NAME | --baseline NAME] [--perf]   # per-function cost in neoc
kit bench                       # paired timing against each OpenResty reference only
kit neoc run ...                # neoc with the built module on LUA_CPATH; also luajit, resty, sh
```

`--perf` needs `--privileged`. Test only through the kit: the spec, bench and feature coverage treat the built library
as a black box, in the same container, with the image's neoc. Outside the kit, only
`NEOC_REGENERATE=1 cargo test --no-default-features --lib` (rewrite the declarations) and `cargo fmt` (rustfmt's
default style, no configuration) are needed.

## Change a module

1. **Say it first.** Add or change the user story or scenario in `features/` that describes the behaviour, from the
   module developer's side, one scenario or more per acceptance criterion (fd-build's executable specs). Run
   `kit spec --no-bench` and see it fail. [Writing the features](references/spec.md)
2. **Record baselines** before touching code: `kit units -- --save-baseline=before`, and for each operation the change
   touches `kit profile OP --side neoc --save-baseline before`.
3. **Make the change**, keeping the module's conventions. [Layout and API](references/module.md)
4. **Check it:** `kit doctor --strict`, `kit lint`, `kit spec`, `kit spec --coverage --no-bench`,
   `kit coverage-units`, `kit units -- --baseline=before`, `kit profile OP --side neoc --baseline before`.
5. **Report the numbers** with the change: each unit's and operation's instructions per call before and after, the
   functions that moved, the bench ratios and both coverage figures. [Performance](references/performance.md),
   [Coverage](references/coverage.md)

A change is not done while `doctor --strict` reports a finding, `lint` fails, a scenario fails, either coverage gate
is under 100% of lines, a unit or operation costs more instructions than its baseline without a stated reason, a gated
bench ratio is over its `max_ratio` (1.5) on Linux CI (a ratio over `warn_ratio`, 1.1, passes, but say why in the
change), or the declarations are not the ones the schema generates.

## Keep this skill current

This skill is the shared memory of how modules are built. When a piece of work changes a process (a kit command, a
workflow input, a convention, a gate, a DRY rule) or turns up something the next agent should know (a pitfall, a
measured cost, a fix that took a while to find), update the skill in the same piece of work:

1. Edit it in [flying-dice/neoc-module-dev-skill](https://github.com/flying-dice/neoc-module-dev-skill), never inside a
   module's `.agents/skills/neoc-module-dev` submodule.
2. Keep it to what has been run: every command must work in the published kit, and every number must come from a
   measurement.
3. Push to `main`, then bump the submodule in the module repository you are working in
   (`git submodule update --remote .agents/skills/neoc-module-dev`) and commit the new pin with your change. When the
   change is to how every module is laid out, change the template (neoc-module-template) and the kit's DRY rules in
   NeoC with it.
