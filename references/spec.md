# The executable spec

`features/*.feature` is the module's specification, run by cucumber-rs (`tests/spec.rs`) against the built library as
a black box. Write it for the person who uses the module: when the stories are complete, every line of `src/` runs
under them (the feature coverage gate); a line no story reaches is a missing story or code nobody needs.

## Stories, not functions

Organise features by what a module developer needs, not by function name. Each opens with one story:

```gherkin
Feature: Edit a JSON document without corrupting it
  As a module developer
  I want a document I decode and encode again to come back the same
  So that I can read a file or a response, change it, and write it back
```

The set simd_json has, as a starting point for any module:

| feature | the need |
|---|---|
| `encode.feature`, `decode.feature` (or the module's own verbs) | pass my data in, get the result out |
| `round-trip.feature` | edit a document without corrupting it (null, empty arrays, numbers) |
| `failures.feature` | be told why something cannot be converted, without a crash; a wrong call fails loudly |
| `untrusted-input.feature` | hostile input (deep nesting, a table that contains itself) refused safely |
| `sizes.feature` | documents from 4 KB to 5 MB, each holding every kind of value, come back the same |
| `require.feature` | load it like any module once installed and granted; refused otherwise |
| `types.feature` | my editor knows the whole API |
| `performance.feature` (`@kit`) | about as fast as the OpenResty equivalent: never more than 50% slower, warned over 10% |

- One behaviour per scenario, named by what it means: "An empty array stays an array, and an empty object an object".
- Concrete Luau and the module's real output in the steps: `When I encode { "build", "release", 3 }`,
  `Then I get the JSON ["build","release",3]`.
- Specify the contract a script sees: the value, `nil` and an error for content (check its message), a raise for a
  wrong argument, sentinels such as `simd_json.null`.
- Never mention the test machinery: no HTTP, request IDs, error codes, hosts or competitors (except in performance).
- Unordered output is compared for equivalence ("Then I get JSON equivalent to …"), ordered output exactly.
- Gherkin table cells only escape `\|`, `\\` and `\n`: put other backslashes in step text, and name inputs a cell
  cannot spell (`a table that contains itself`, `text that is not UTF-8`, `empty text`) and map them in the steps.
- Avoid step wordings where one is a prefix of another ("I decode …" and "I decode and encode …"): cucumber-rs fails
  on an ambiguous match. Prefer "When the JSON … is decoded and encoded again".

`types.feature` keeps the declarations complete: every member the built module exports is declared, a function as a
function, and every declaration is exported. List the exports from the library loaded in neoc (`pairs` over the
module table); read the members from `export type <name> = { … }` in the shipped `types/<name>.d.luau`.

`performance.feature` reads the kit's bench report; its bound matches `max_ratio` in `bench/kit.toml` (1.5).

`sizes.feature` builds each document in the scenario's Luau script by repeating one record that holds every kind of
value (for JSON: object, array, nesting, empty array and object, text with escapes and non-ASCII, negative, fraction,
exponent, true, false, null) until it reaches the size, decodes and encodes it, and prints both; the Rust step compares
them with an independent parser, numbers by value (`1.5e3` written back as `1500` is the same number).

## Steps

`tests/spec.rs` is a `[[test]] name = "spec", harness = false` target with dev-dependencies `cucumber`, `futures` and
`serde_json`. The kit runs it with three variables; the spec must not build, find or bench the library itself:

- `NEOC`: the neoc binary.
- `SPEC_LIBRARY`: the built `neoc-<name>.so`; its folder goes on `LUA_CPATH`.
- `SPEC_BENCH_REPORT`: the bench report; `@kit` scenarios run only when it is set.

Each scenario writes one Luau script that requires the module and prints one result line; the Rust steps judge it.

- Compare JSON (or whatever the module produces) in Rust with an independent parser, never with the module under test.
  Compare Luau values in Luau, where `nil` and a null sentinel differ.
- An mlua-ir error is a table: print `err.message`. A raised error is an mlua error whose text includes a traceback:
  flatten it to one line (`string.gsub(tostring(e), "%s+", " ")`) before printing.
- Fail at once, naming the `kit spec` command, when a variable is missing.
- Prove a new step can fail by breaking an expectation once.
