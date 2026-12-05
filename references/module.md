# Module layout and conventions

```
Cargo.toml              cdylib + rlib named <name>; features: default = ["module"], module = ["mlua/module"]
.cargo/config.toml      macOS: -undefined dynamic_lookup (Luau comes from the neoc that loads the library)
src/lib.rs              the mlua-ir module (the API) and the luaopen entry
src/<file>.rs           the work: building and walking values on the raw Lua stack
src/<file>_tests.rs     unit tests of <file>.rs, run with Luau embedded           references/coverage.md
examples/declarations.rs  prints the declarations the schema generates
types/<name>.d.luau     those declarations, committed, for luau-lsp
features/*.feature      the executable spec                                      references/spec.md
tests/spec.rs           its cucumber-rs steps
benches/units.rs        gungraun unit benches                                    references/performance.md
bench/kit.toml          module name and path, gate, references; bench/bench.lua: workloads, one adapter per side
.github/workflows/      ci.yml and release.yml calling NeoC's reusable workflows references/ci.md
.agents/skills/neoc-module-dev   this skill (submodule); .claude/skills/neoc-module-dev links to it
LICENSE-MIT, LICENSE-APACHE      MIT OR Apache-2.0, as NeoC
```

## The API is an mlua-ir module

Write the surface with `#[mlua_ir::module("<name>")] mod api { … }` (mlua-ir at the rev NeoC pins), so the luau-lsp
declarations are generated from the Rust signatures and doc comments:

```rust
#[cfg_attr(feature = "module", mlua::lua_module)]
pub fn simd_json(lua: &Lua) -> LuaResult<LuaTable> { api::__mlua_ir_install(lua) }

#[cfg(not(feature = "module"))]                   // dev and tests only: not in the shipped library
pub fn schema() -> mlua_ir::ir::Ir { mlua_ir::schema(env!("CARGO_PKG_VERSION")) }

#[cfg(feature = "module")]
neoc_module::abi!();
```

- **Functions** take `lua: &Lua` first when they need the state, `mlua_ir::Bytes` for text that may not be UTF-8
  (an owned copy), `mlua_ir::Live<Reason>` for any value passed through unconverted, and return
  `mlua::Result<Result<T, E>>`: the outer error raises (Lua itself failed), the inner is `nil, err`.
- **Errors** are enums deriving `thiserror::Error`, `Serialize` and `mlua_ir::LuaError` with
  `#[serde(tag = "kind", rename_all = "snake_case")]`; a script gets `{ kind, …fields, message, op }`.
- **Values with no fixed shape** are `mlua_ir::unknown_reason!` types (`Unknown`/`Live`) that say why.
- **Constants** are `pub const`; a non-primitive one is a small type implementing `Shape` and `IntoLuaRet`
  (simd_json's `null` returns the null light userdata).
- **Every function has a ```luau example** in its doc comment. `src/lib_tests.rs` asserts that
  `types/<name>.d.luau` equals `mlua_ir_gen::luau::file(&schema())` and runs every example. Regenerate with
  `cargo run --no-default-features --example declarations > types/<name>.d.luau`.

## Bulk data stays off mlua's conversions

mlua's serde bridge (`to_value`, `from_value`, `SerializableValue`) makes every value an mlua reference
(`lua_xpush`, `lua_xmove`, `ValueRef` drops) plus an intermediate tree: it made a serde_json port 2–4× slower than
OpenResty's cjson. Inside the API functions, do the work on the raw stack through `Lua::exec_raw`:

- Decode: prefer the crate's own fast representation when it has one: simd_json walks simd-json's tape of parsed
  nodes (`simd::to_tape`, iterated, not indexed) and pushes each with `mlua::ffi` (`lua_createtable`,
  `lua_pushlstring_`, `lua_rawseti_`, `lua_rawset`), no tree. A serde `Visitor` works for any serde crate but must
  implement `expecting()` (and tempts `visit_none`), which no story reaches, so feature coverage cannot be 100%.
  Return the root as one value.
- Encode: walk the table in place with `lua_next`/`lua_rawgeti_` into the crate's serializer; stop the array check
  at the first key that is not a positive integer.
- Inside `exec_raw` leave exactly the values to return, reset the stack on failure, and turn a failure into the inner
  error. Express the outer result with `.map(…)`, not `?` on its own line (see coverage.md).

Measured on simd_json: the mlua-ir call adds about 3,500–9,500 instructions per call against raw C functions (+0.6–1.6%
on a 96-job document, +0.0–0.1% on a 500-record one); the per-value work is unchanged. A required library is as fast
per call as a module linked into neoc; what costs is conversion code.

## Conventions

- **One name.** The `[lib]` name, `luaopen_<name>`, `require("<name>")` and the grant are one identifier. Import the
  wrapped crate under another name if it clashes (`simd = { package = "simd-json" }`). The installed file is
  `neoc-<name>.so`, found by `LUA_CPATH=/install/neoc-?.so`.
- **Pins.** `mlua = "=0.12.2"` with `luau` (the neoc ABI), `neoc-module` and mlua-ir at the NeoC version the kit is
  (references/ci.md), gungraun at the kit's runner version (0.20.1).
- **Errors.** A wrong argument raises (mlua-ir's argument check: "expected a string, got 42"). Content the module
  cannot convert returns `nil, err`. Note that mlua-ir passes a missing argument as `nil`.
- **Limits.** Bound recursion (128 levels) and anything a caller can make large; a table that contains itself must
  fail, not overflow. With the depth bounded, the stack never reaches Luau's limit: grow it with `lua_checkstack` and
  `debug_assert!` the result rather than writing an error branch nothing can take.
- **Arrays.** Decoded arrays carry the metatable neoc publishes in the registry as `neoc.array_metatable` (the neoc of
  the pinned version always does: no fallback), so an empty one round-trips as `[]`; an encoder writes an empty table
  with it as an array and any other empty table as `{}`. Unit tests embed Luau without neoc, so their Lua state
  publishes a marker the same way (`crate::testing::lua()`).
