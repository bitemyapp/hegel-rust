# First Milestone: Native Runtime Implementation Steps

This document carves the "suggested first milestone" out of `docs/rust-native-runtime-plan.md` and turns it into an implementation sequence.

## Milestone Goal

Ship an in-process native runtime that passes the current integer, boolean, text, binary, tuple, list, and database replay paths without spawning `hegel-core`.

For this milestone, "done" means:

- `Hegel::run()` no longer requires `HegelSession::get()` or any subprocess.
- `tc.draw(...)` works natively for the schema-backed generator subset listed below.
- integer shrinking is good enough to make `tests/test_database_key.rs` pass with the current `1_000_000` expectation.
- the existing public API remains unchanged.

## Code Review Observations That Shape the Plan

### 1. The first milestone can ride almost entirely on `BasicGenerator`

This is the most important implementation shortcut in the current codebase.

- `BasicGenerator::do_draw()` already funnels schema-backed draws through one hook: `generate_raw(tc, schema)`.
- `Mapped::as_basic()` preserves the schema fast path by composing the parse closure instead of dropping down to imperative generation.
- `VecGenerator::do_draw()` uses the schema fast path whenever the element generator is basic.
- tuple generators do the same thing: if every element is basic, they collapse to a single tuple schema.

That means the first milestone does **not** need to support:

- `start_span` / `stop_span`
- `new_collection` / `collection_more` / `collection_reject`
- `new_pool` / `pool_add` / `pool_generate`
- imperative generators from `compose!`, `#[composite]`, `flat_map`, or `filter`

as long as the milestone gate is restricted to generators that already stay on the `BasicGenerator` path.

### 2. The right first abstraction is not a full Conjecture port

For the in-scope generator set, each top-level schema-backed `tc.draw(...)` can be recorded as one raw `ciborium::Value`.

Examples:

- `tc.draw(integers::<i64>())` is one raw integer value.
- `tc.draw(tuples!(integers(), booleans()))` is one raw CBOR array representing the whole tuple.
- `tc.draw(vecs(integers::<i32>()))` is one raw CBOR array representing the whole list.

That means the first milestone can use a **schema result tape**:

- one entry per `generate_raw(...)` call,
- each entry stores the schema and the raw value returned,
- replay just feeds the same raw values back in the same order.

This is much simpler than a general choice stream and is sufficient for the milestone's in-scope tests.

### 3. Integer generation cannot be naive uniform RNG

The current test suite uses `find_any(...)` over up to 1000 test cases and expects to see:

- exact min and max values,
- values from both halves of the range,
- this across `i8` through `u128`.

A naive uniform sampler over large domains will fail those tests. The native integer generator must intentionally bias toward:

- `min`
- `max`
- `0`
- `1`
- `-1` where signed
- values near both bounds
- representative interior values

### 4. Database replay is a hard milestone requirement

`tests/test_database_key.rs` is not just testing persistence. It also proves:

- the failing example is shrunk,
- the shrunk example is replayed first on the next run,
- replay is keyed by `database_key`,
- failures do not leak across tests.

This milestone therefore needs:

- a real shrink loop,
- a stable on-disk example format,
- replay-before-fresh-generation semantics.

### 5. Some nearby tests should be explicitly deferred

The following paths fall off the schema fast path or require bigger engine work and should not be accidental milestone scope creep:

- `filter()` and `flat_map()`
- `compose!` and `#[hegel::composite]`
- arrays with filtered elements
- hash sets and hash maps
- floats
- `one_of` / `optional`
- stateful testing
- health checks
- flaky detection
- Antithesis support

## In-Scope Surface for This Milestone

### Generators

- `booleans`
- `integers`
- `text`
- `binary`
- tuples where all elements are basic
- `vecs` where the element generator is basic
- mapped versions of the above when they stay basic

### Settings / runtime behavior

- `test_cases`
- `seed`
- `derandomize`
- `database`
- `database_key`
- final replay of failing examples
- the existing high-level failure panic behavior

### Existing tests that should become milestone gates

- `tests/test_settings.rs`
- `tests/test_hegel_test.rs`
  - only the basic settings/database cases, not installation-specific behavior
- `tests/test_integers.rs`
- tuple cases from `tests/test_tuples.rs` that only use booleans, integers, text, and mapped basic generators
- vec/binary cases from `tests/test_collections.rs` that stay on the list schema path
- `tests/test_database_key.rs`
- `tests/common/utils.rs` helper flows (`assert_all_examples`, `find_any`, `check_can_generate_examples`)

### New tests to add immediately

The repo has indirect coverage for booleans and text, but not enough direct native-runtime coverage. Add:

- dedicated boolean distribution/smoke tests
- dedicated text smoke tests
- list replay/shrink smoke tests
- database serialization round-trip tests for the new on-disk format

## Implementation Steps

### Step 1: Freeze the exact milestone acceptance set

- Create a temporary milestone test list in the tracking issue or CI config.
- Split tests into:
  - milestone gates,
  - explicitly deferred tests.
- Add the missing direct boolean/text tests before refactoring so there is no ambiguity about regressions.

Exit criterion:

- there is a known, finite test list that defines milestone success.

### Step 2: Insert a native runtime boundary without deleting the old code yet

Refactor the current protocol-shaped runtime so `runner.rs` and `test_case.rs` stop depending directly on `Connection` and `Channel`.

Suggested shape:

- add a new internal `runtime` module
- define a trait or enum-backed boundary that supports:
  - start a run
  - request a generated raw value for a schema
  - mark test case complete
  - replay a stored example

Concrete code touchpoints:

- `src/runner.rs`
- `src/test_case.rs`
- `src/lib.rs`

Goal:

- `generate_raw(...)` should dispatch through the new boundary,
- not directly through `send_request("generate", ...)`.

Do **not** delete protocol code in this step. Get the new seam in place first.

Exit criterion:

- the old backend still works,
- but the code has one clear place where a native backend can be plugged in.

### Step 3: Replace "request/response" generation with a schema result tape

Implement a native example representation for the milestone:

- one tape entry per `generate_raw(...)` call
- each entry stores:
  - the schema
  - the raw `ciborium::Value`

Add two execution modes:

- fresh generation mode
- replay mode

Generation mode behavior:

- when `generate_raw(...)` is called, synthesize a raw value from the schema and append it to the tape.

Replay mode behavior:

- when `generate_raw(...)` is called, return the next stored raw value,
- assert the draw order matches the expected tape shape.

Concrete code touchpoints:

- `src/test_case.rs`
- `src/generators/generators.rs`
- a new `src/runtime/example.rs` or equivalent

Keep using:

- `deserialize_value(...)`
- `generators::value::HegelValue`

so the first milestone reuses the current raw-value-to-Rust conversion path instead of reworking deserialization too early.

Exit criterion:

- a single test case can be generated, recorded, and replayed without any subprocess or protocol packets.

### Step 4: Implement a native schema interpreter for the milestone schemas

Implement generation and validation for:

- `boolean`
- `integer`
- `string`
- `binary`
- `tuple`
- `list`

Rules:

- honor `min_value` / `max_value`
- honor `min_size` / `max_size`
- honor `unique` for lists
- preserve nested schemas
- return raw `ciborium::Value` objects compatible with the existing parse closures

Important design choice:

- implement tuple and list recursively over the same schema interpreter,
- do not special-case Rust tuples or `Vec<T>` at the runtime boundary.

Concrete code touchpoints:

- new `src/runtime/schema.rs` or equivalent
- `src/generators/numeric.rs`
- `src/generators/strings.rs`
- `src/generators/tuples.rs`
- `src/generators/collections.rs`

Exit criterion:

- the schema interpreter can materialize raw values for all in-scope schema forms,
- mapped tuple/list tests still work via the existing `BasicGenerator::map()` parse composition.

### Step 5: Implement boundary-biased integer generation

Do this early, because the milestone test suite depends on it.

Required behavior:

- hit exact `min` and `max` often enough to satisfy `find_any(...)`
- still explore interior values
- work for signed, unsigned, and 128-bit types

Recommended candidate pool per integer draw:

- `min`
- `max`
- `0` if in range
- `1` if in range
- `-1` if in range
- `min + 1` if valid
- `max - 1` if valid
- midpoint(s)
- a few random interior samples

Then choose among those candidates with weighted randomness before falling back to general random generation.

Exit criterion:

- `tests/test_integers.rs` passes reliably under the native backend.

### Step 6: Replace the protocol-driven run loop with a local example loop

Rework `Hegel::run()` so it no longer waits for `test_case` / `test_done` events from a server.

Native loop responsibilities:

- load replay candidates from the database first
- run fresh examples until:
  - a failure is found and shrunk,
  - or `test_cases` valid/invalid attempts are exhausted per current semantics
- collect the minimal interesting example
- replay the final interesting example with draw printing enabled

Preserve:

- `ASSUME_FAIL_STRING` behavior
- `STOP_TEST_STRING` handling for the native runtime where applicable
- final `panic!("Property test failed")`

Concrete code touchpoints:

- `src/runner.rs`
- `src/test_case.rs`
- `src/control.rs` only if panic-hook context still depends on it

Exit criterion:

- `Hegel::run()` can execute many local examples with no protocol or subprocess involvement.

### Step 7: Implement the first shrinker over the schema result tape

This shrinker only needs to handle the milestone schemas, but it must be real.

Implement recursive shrink operations for raw values:

- booleans: prefer `false`
- integers: shrink toward the smallest value that still fails
- strings: shorten first, then simplify characters
- binary: shorten first, then simplify bytes
- tuples: shrink fields left-to-right
- lists:
  - shrink length first
  - then shrink elements left-to-right
  - preserve uniqueness when required

Suggested architecture:

- schema-aware `shrink_value(schema, raw)` iterator
- outer loop in the runner that:
  - applies a candidate shrink,
  - replays the whole test with the modified tape,
  - keeps the candidate if the example is still interesting

Important milestone target:

- shrinking `assert!(n < 1_000_000)` from a failing `i64` must converge to exactly `1_000_000`.

Exit criterion:

- `tests/test_database_key.rs` produces the expected shrunk integer.

### Step 8: Implement example database persistence and replay

Add a native database layer that stores the shrunk schema result tape.

Required behavior:

- replay stored examples before fresh generation
- keep examples isolated by `database_key`
- persist shrunk failures on a failing run
- avoid cross-test contamination

Suggested format for the first milestone:

- one file per `database_key`
- CBOR or JSON containing:
  - milestone format version
  - list of raw tape entries
  - optional schema snapshots if useful for validation

Do not overdesign this yet. The milestone needs stable replay, not a perfect long-term format.

Concrete code touchpoints:

- `src/runner.rs`
- a new `src/runtime/database.rs` or equivalent
- `tests/test_database_key.rs`
- `tests/test_hegel_test.rs`

Exit criterion:

- the second run replays the stored shrunk example first,
- unrelated tests do not replay each other's stored failures.

### Step 9: Preserve current draw and failure reporting for the in-scope path

Keep the behavior that matters for developer feedback:

- `Draw N: ...` output on final replay
- `tc.note(...)` still only appears on final replay
- final failure still routes through the existing panic and backtrace code

For this milestone, do not chase perfect parity for every server-era edge case. Preserve the output shape used by the in-scope tests and keep the rest for later milestones.

Concrete code touchpoints:

- `src/test_case.rs`
- `src/runner.rs`

Exit criterion:

- failing native runs still produce readable final replay output,
- no subprocess-specific wording leaks into the happy path.

### Step 10: Make the native backend the default for the milestone scope

Once the native path is green:

- stop calling `HegelSession::get()` from the main `run()` path
- stop requiring `uv` and `hegel-core` for milestone-gated tests
- leave protocol code in the tree if needed for deferred work, but do not rely on it in the primary path

This step is where the milestone actually removes the offensive architecture, even if some old code still exists temporarily.

Exit criterion:

- the milestone test set passes on a machine with no Python tooling installed.

## Explicit Deferrals

These should stay out of the first milestone unless they turn out to be nearly free:

- floats
- regex strings
- `one_of`
- `optional`
- arrays as an explicit gate
- hash sets
- hash maps
- `filter`
- `flat_map`
- `compose!`
- `#[hegel::composite]`
- stateful testing
- health checks
- flaky detection
- Antithesis support
- install-error tests that assume `uv` is required

Note on arrays:

- arrays of basic elements will probably start working quickly once tuple schemas are native,
- but arrays of filtered elements still require the imperative path and should not define the milestone.

## Recommended File-by-File Order

1. Add `src/runtime/` with tape, schema interpreter, and database modules.
2. Refactor `src/test_case.rs` so `generate_raw(...)` no longer assumes a protocol channel.
3. Refactor `src/runner.rs` to drive a local run loop and shrink loop.
4. Keep `src/generators/generators.rs`, `src/generators/numeric.rs`, `src/generators/strings.rs`, `src/generators/tuples.rs`, and `src/generators/collections.rs` mostly intact, relying on their existing schema builders.
5. Add new direct milestone tests.
6. Only after the native path is green, start pruning protocol-only code.

## Milestone Definition of Done

- no subprocess is spawned during the milestone test set
- integer, boolean, text, binary, tuple, list, and database replay gates pass
- `find_any(...)` still works for the integer tests
- the shrunk replayed integer in `tests/test_database_key.rs` is exactly `1_000_000`
- users do not need `uv` or `hegel-core` to run the milestone-gated tests

## What This Milestone Buys Us

If we do it this way, we remove the Python runtime dependency from the most common schema-backed property tests first, using the code structure already present in the repo instead of fighting it. Then the later milestones can focus on the genuinely hard parts: imperative generators, stateful testing, health checks, and full flakiness semantics.
