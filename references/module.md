# Module layout and conventions

```
Cargo.toml              cdylib + rlib named <name>; features: default = ["module"], module = ["mlua/module"]
.cargo/config.toml      macOS: -undefined dynamic_lookup (Luau comes from the neoc that loads the library)
src/lib.rs              pub fn <name>(lua) -> table, #[cfg_attr(feature = "module", mlua::lua_module)]
                        and #[cfg(feature = "module")] neoc_module::abi!()
features/*.feature      the executable spec                       references/spec.md
tests/spec.rs           its cucumber-rs steps
benches/units.rs        gungraun unit benches                     references/performance.md
bench/kit.toml          module name and path, gate, references    bench/bench.lua: workloads, one per side
types/<name>.d.luau     declarations for luau-lsp
README.md               what it does, how to use it, the kit commands
```

- **One name.** The crate's `[lib]` name, `luaopen_<name>`, `require("<name>")` and the grant are the same
  identifier. Import the wrapped crate under another name if it clashes (`simd = { package = "simd-json" }`).
  The installed file is `neoc-<name>.so`, found by `LUA_CPATH=/install/neoc-?.so`.
- **Pins.** `mlua = "=0.12.2"` with `luau` (the neoc ABI), `neoc-module` from the NeoC release the kit's
  neoc comes from, and gungraun at the kit's runner version (0.20.1).
- **Errors.** A wrong argument raises. Content the module cannot convert returns `nil, message`.
- **Limits.** Bound recursion (128 levels) and anything a caller can make large; a table that contains itself
  must fail, not overflow.
- **Hot paths do not go through mlua's serde bridge** (`lua.to_value`, `from_value`, `SerializableValue`):
  every value becomes an mlua reference (`lua_xpush`, `lua_xmove`, `ValueRef` drops) and an intermediate tree.
  For bulk data write plain Lua C functions (`lua.create_c_function`): push straight onto the stack while the
  crate parses (a serde `Visitor` over `mlua::ffi`), and walk tables in place with `lua_next` into the crate's
  serializer. In simd_json that took decode from 4× slower than OpenResty's cjson to faster. Raise only through
  `lua_error` with no Rust value alive, and reset the stack before returning an error.
- **Loading costs nothing per call.** A required library is as fast per call as a module linked into neoc;
  what costs is conversion code.
