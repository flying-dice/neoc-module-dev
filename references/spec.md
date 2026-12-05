# The executable spec

`features/*.feature` is the module's specification, run by cucumber-rs (`tests/spec.rs`) against the built
library. Write it for the person who uses the module.

## Stories

Each feature opens with one story from the module developer's side:

```gherkin
Feature: Encode my data as JSON
  As a module developer
  I want a library I can pass my Luau data to
  So that I can encode it as JSON for an API, a file or a log
```

- One behaviour per scenario, named by what it means: "A table with keys 1 to n becomes an array".
- Concrete Luau and the module's real output in the steps: `When I encode { "build", "release", 3 }`,
  `Then I get the JSON ["build","release",3]`.
- Specify the contract a script sees: the value, `nil` and a message for content errors, a raised error for
  a wrong argument, sentinels such as `simd_json.null`.
- Never mention the test machinery: no HTTP, request IDs, error codes, hosts or competitors.
- Unordered output is compared for equivalence ("Then I get JSON equivalent to …"), ordered output exactly.
- Speed is its own story, `performance.feature`, tagged `@kit`: "As a module developer moving code from
  OpenResty to neoc I want … at least as fast as …". Its steps read the kit's bench report.
- Gherkin table cells only escape `\|`, `\\` and `\n`. Put text with other backslashes in step text, and
  name inputs a cell cannot spell (`a table that contains itself`) and map them in the steps.

Typical features: `require.feature` (installed and granted, not granted, not installed), one feature per
direction or capability (`encode.feature`, `decode.feature`), `types.feature`, `performance.feature`.

`types.feature` keeps `types/<name>.d.luau` complete: every member the built module exports is declared, a
function as a function, and every declaration is exported. List the exports from the library loaded in neoc
(`pairs` over the module table); read the declarations from the file the release ships.

## Steps

`tests/spec.rs` is a `[[test]] name = "spec", harness = false` target with dev-dependencies `cucumber`,
`futures` and `serde_json`. The kit runs it with three variables and the spec must not build, find or bench
the library itself:

- `NEOC`: the neoc binary.
- `SPEC_LIBRARY`: the built `neoc-<name>.so`; its folder goes on `LUA_CPATH`.
- `SPEC_BENCH_REPORT`: the bench report; `@kit` scenarios run only when it is set.

Each scenario writes one Luau script that requires the module and prints one result line; the Rust steps
judge it. Compare JSON (or the format the module produces) in Rust with an independent parser, never with
the module under test. Compare Luau values in Luau, where `nil` and a null sentinel differ. Fail at once with
the `kit spec` command when a variable is missing. Prove a new step can fail by breaking an expectation once.
