# Plan: Replace `hegel-core` With a Native Rust Runtime

## Goal

Remove the runtime dependency on the Python `hegel-core` server and the Hypothesis engine while preserving the public Rust API and the user-visible behavior that matters:

- `#[hegel::test]`, `#[hegel::composite]`, `#[hegel::state_machine]`, and derived generators keep working.
- Test execution stays in-process.
- Shrinking, replay, database persistence, health checks, flaky detection, and failure reporting remain first-class features.
- Users no longer need `uv`, `.hegel/venv`, `HEGEL_SERVER_COMMAND`, or a spawned subprocess.

## Scope

This rewrite is not just "port a few primitive generators." The current crate is a Rust client around a property-testing engine that lives on the other side of a protocol boundary. Replacing the server means moving all engine responsibilities into Rust.

The plan below assumes:

- The public API stays stable unless we explicitly choose to break it.
- Internal modules can be heavily refactored.
- Exact byte-for-byte parity with Hypothesis shrinking is not required, but comparable user experience is.

## Current Dependency Surface

Today the Rust crate depends on the server for the following commands and semantics:

| Current server responsibility | Rust-side call sites |
| --- | --- |
| Start a test run | `run_test` |
| Draw a value from a schema | `generate` |
| Structural shrinking boundaries | `start_span`, `stop_span` |
| Collection sizing and rejection | `new_collection`, `collection_more`, `collection_reject` |
| Stateful variable pools | `new_pool`, `pool_add`, `pool_generate` |
| Final case status | `mark_complete` |
| Replay of interesting examples | `test_case` / `test_done` event loop |
| Health checks and flakiness detection | server result payloads |
| Example database | server-side persistence and replay |

The current schema and combinator surface that the native runtime must support:

- `const`
- `null`
- `boolean`
- `integer`
- `float`
- `string`
- `regex`
- `binary`
- `email`
- `url`
- `domain`
- `ipv4`
- `ipv6`
- `date`
- `time`
- `datetime`
- `tuple`
- `list`
- `dict`
- `one_of`

The current user-facing generator surface that the native runtime must preserve:

- `booleans`, `just`, `unit`
- `integers` for all supported integer types
- `floats` for `f32` and `f64`
- `text`, `from_regex`, `binary`, `emails`, `urls`, `domains`, `ip_addresses`, `dates`, `times`, `datetimes`
- `sampled_from`, `one_of`, `optional`, `map`, `flat_map`, `filter`
- `vecs`, `hashsets`, `hashmaps`, `fixed_dicts`, `arrays`, tuples 2-12
- `default::<T>()`, `derive(DefaultGenerator)`, `derive_generator!`
- `#[hegel::composite]`
- `stateful::variables` and `stateful::run`
- `randoms()` behind the `rand` feature

## Required Workstreams

### 1. Introduce an Internal Engine Boundary

- Add a Rust-native engine abstraction so `runner.rs`, `test_case.rs`, and generators stop speaking in terms of packets, channels, and server commands.
- Convert the current protocol-shaped calls into direct engine operations.
- Keep the public API stable while changing the internals.
- Decide whether to keep a protocol-compatible layer temporarily for incremental migration or delete the protocol boundary immediately.

### 2. Replace the Process/Protocol Runtime

- Remove subprocess spawning from the main execution path.
- Remove `uv` installation logic, `.hegel/venv`, `HEGEL_SERVER_COMMAND`, and server log handling.
- Replace the current `HegelSession` connection lifecycle with an in-process session/runtime object.
- Preserve support for multiple sequential `Hegel::run()` calls in one test process.
- Preserve concurrency guarantees expected by the current test runner.

### 3. Define the Native Choice Stream Model

- Represent the sequence of choices made during generation in a deterministic, replayable format.
- Represent spans, labels, discard markers, and structural boundaries.
- Support replay of an existing choice stream.
- Support truncation and "ran out of data" behavior analogous to `StopTest`.
- Support storing enough metadata to drive shrinking and flaky detection.

This is the core abstraction. Without it, shrinking and replay will turn into ad hoc per-generator logic.

### 4. Implement the Native Test Runner

- Run up to `Settings::test_cases` examples.
- Support `seed` and `derandomize`.
- Record whether examples are valid, invalid, or interesting.
- Replay interesting examples after shrinking.
- Preserve final failure behavior: a failing property still panics with the current high-level shape.
- Keep the current panic-hook behavior and final replay output model.

### 5. Implement a Shrinker

- Shrink the choice stream, not just already-materialized Rust values.
- Support structural shrinking via spans so composite generators shrink coherently.
- Support deletion, simplification, and local rewrites of choices.
- Preserve replay determinism while shrinking.
- Ensure shrinking can continue across `map`, `flat_map`, `filter`, `optional`, `one_of`, and stateful runs.

Minimum shrink operations likely required:

- Integer simplification toward zero or configured bounds.
- Float simplification with special handling for `NaN`, infinities, and open/closed bounds.
- String and binary shortening plus element simplification.
- Collection shortening and element simplification.
- Tuple field simplification.
- `one_of` branch simplification toward earlier branches.
- Optional simplification toward `None`.
- Sampled-from index simplification toward lower indices.
- Stateful step-count simplification and earlier-rule simplification where possible.

### 6. Port Primitive Generators

- Boolean generation and shrinking.
- Integer generation and shrinking for all supported Rust integer types.
- Float generation and shrinking, including:
  - `allow_nan`
  - `allow_infinity`
  - `exclude_min`
  - `exclude_max`
  - bounded and unbounded domains
- Unicode text generation and shrinking.
- Binary generation and shrinking.
- Regex-based string generation and shrinking.
- Email, URL, domain, IP, date, time, and datetime generation.
- Constant and null schema handling.

The highest-risk primitive is regex generation. We should choose early whether to:

- build directly on an existing Rust crate,
- vendor or port an implementation,
- or narrow behavior temporarily behind an explicit compatibility note.

### 7. Port Structured Generators and Combinators

- `tuple`
- fixed-size arrays
- `list`
- unique lists / hash sets
- `dict` / hash maps
- fixed dictionaries
- `one_of`
- `optional`
- `sampled_from`
- `map`
- `flat_map`
- `filter`

Important constraint:

- These must compose through the choice stream and shrinker, not bypass them.

### 8. Port Collection Management Semantics

- Replace `new_collection`, `collection_more`, and `collection_reject` with native collection controllers.
- Preserve current behavior around `min_size`, `max_size`, uniqueness, and rejection loops.
- Preserve "collection sizing is shrink-aware" semantics instead of generating a size up front and calling it done.

### 9. Port Stateful Testing Support

- Replace `new_pool`, `pool_add`, and `pool_generate` with native variable-pool support.
- Preserve the semantics of drawing an existing variable vs consuming one.
- Preserve shrink-aware rule selection and variable reuse.
- Preserve the current step-cap behavior and shrink-to-shorter-run behavior in `stateful::run`.
- Ensure invariants and assumptions interact correctly with shrinking and invalid examples.

### 10. Reimplement Example Database Support

- Preserve `database(Some(path))`, `database(None)`, and CI defaults.
- Preserve `database_key` behavior so failing examples replay for the right test and do not leak across tests.
- Decide whether to keep the current on-disk format or define a new Rust-native format.
- Support replaying stored failing examples before generating fresh ones.
- Persist shrunk failures after a failing run.

### 11. Reimplement Health Checks

- `FilterTooMuch`
- `TooSlow`
- `TestCasesTooLarge`
- `LargeInitialTestCase`

Required decisions:

- Define the exact accounting model in Rust.
- Decide whether the thresholds need to match current behavior or just remain directionally compatible.
- Preserve `suppress_health_check`.

### 12. Reimplement Flaky Detection

- Detect non-deterministic generation when the same choice stream causes different `draw()` structure.
- Detect non-deterministic test outcomes when replaying the same example.
- Preserve the distinction between flaky generation and flaky test results.
- Preserve the current user-facing panic messages closely enough for tests and documentation.

### 13. Preserve Reporting and Output Semantics

- `Draw N: ...` reporting during final replay.
- `tc.note(...)` output only on final replay.
- Panic capture and filtered/full backtrace handling.
- Final failure panic after replay.
- Current formatting shape tested by `tests/test_output.rs`.

### 14. Preserve Macro and Derive Behavior

- `#[hegel::test]`
- `#[hegel::composite]`
- `#[hegel::state_machine]`
- `derive(DefaultGenerator)`
- `derive_generator!`

The goal is for these to require little or no user-facing change. Most of the rewrite should stay behind the runtime boundary.

### 15. Preserve Feature-Flagged Behavior

- `rand` feature and `randoms()` semantics.
- `antithesis` feature and JSONL assertion emission.

### 16. Build a New Test Strategy

- Keep and expand the Rust unit/integration tests already in this repo.
- Replace tests that only validate Python-install behavior.
- Replace or port the Python conformance suite in `tests/conformance/`.
- Add native-engine-specific determinism, replay, and shrink regression tests.
- Add differential tests while both implementations exist:
  - same seed
  - same generator shape
  - same pass/fail result
  - acceptable shrink quality envelope

### 17. Plan the Cutover and Deletions

After native parity is good enough, remove:

- `src/protocol/*`
- server handshake logic
- `uv` installation path
- `.hegel/server.log` and install-log logic
- `HEGEL_SERVER_COMMAND`
- Python conformance harnesses that only make sense for the server client
- tests that only assert missing-`uv` behavior

## Recommended Implementation Phases

### Phase 0: Freeze the Existing Behavior

- Record current expected behavior with additional regression tests before heavy refactoring.
- Add tests around replay, shrinking quality, and flakiness that capture the current contract.

### Phase 1: Insert an Engine Abstraction

- Refactor `runner.rs`, `test_case.rs`, `stateful.rs`, and generator plumbing so the protocol is behind a trait or runtime object.
- Keep the current Python-backed implementation behind that abstraction.

### Phase 2: Native Choice Stream and Replay

- Implement in-process example recording and replay.
- Get a single deterministic example run working without shrinking.
- Route primitive generators through the native engine.

### Phase 3: Primitive Generators and Simple Shrinking

- Booleans, integers, floats, text, binary.
- Basic replay and minimization.
- Database replay for simple failures.

### Phase 4: Structural Shrinking

- Spans, tuples, lists, dicts, optional, one-of, sampled-from.
- Rejection-aware collection sizing.
- Stable final replay output.

### Phase 5: Stateful and Flakiness

- Variable pools.
- Stateful step shrinking.
- Flaky generation and flaky replay detection.
- Health checks.

### Phase 6: Long-Tail Generators and Feature Parity

- Regex.
- Email, URL, domain, IP, date, time, datetime.
- `randoms()` feature parity.
- Antithesis integration verification.

### Phase 7: Cutover

- Make the native engine the default and only backend.
- Delete protocol and install code.
- Rewrite docs and installation instructions.

## Definition of Done

The rewrite is done when all of the following are true:

- Running `cargo test` does not require Python, `uv`, or `hegel-core`.
- The public API remains intact or any breakage is intentional and documented.
- Existing parity tests pass after replacing installation/protocol-specific tests.
- Failing examples shrink to reasonable counterexamples across the existing generator surface.
- Database replay works and is test-covered.
- Flaky generation and flaky result detection are present and test-covered.
- Stateful testing, derive-based generators, and optional features still work.
- README and crate docs no longer mention Python installation or server configuration.

## Open Decisions To Make Early

- How strict should compatibility with Hypothesis shrink quality be?
- Do we preserve the current database format or switch to a Rust-native format?
- Do we keep a temporary dual-backend mode during migration?
- Which crates, if any, do we trust for regex-driven generation and internet-flavored strings?
- Is exact conformance with the current Python-based implementation a release blocker, or is "same API with good native behavior" enough?

## Suggested First Milestone

Ship an internal native engine that can pass the current integer, boolean, text, binary, tuple, list, and database replay tests without spawning a subprocess. That gives us a viable core to build the shrinker and stateful support on top of, and it removes the most offensive part of the current architecture early.
