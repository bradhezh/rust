---
title: 3.2. Testing
---

Unit tests are typically placed in a submodule of the module being tested so they can access its private items. Unit test modules are usually named `tests`, annotated with `#[cfg(test)]` to be included only in test builds (`cargo test`). In contrast, integration tests live in the `tests/` directory, where each file is built as an individual crate during testing. To prevent a shared helper module from being treated as an integration test file, `tests/common/mod.rs` can be used instead of `tests/common.rs`. Note that integration tests in Rust target crate APIs and therefore only apply to library crates. Tests are functions annotated with `#[test]`, either in unit test modules or integration test files, running in parallel threads by default. Additionally, Rust supports documentation tests for library crates, executing code examples inside `///` doc comments.

### Testing

```rust title="src/m/pub_c.rs"
#[cfg(test)]
mod tests;

pub fn add(x: i32, y: i32) -> i32 {
  x + y
}
```

```rust title="src/m/pub_c/tests.rs"
use super::*;

// By default, tests fail if panicking or returning errors, whereas #[should_panic] makes the test
// succeed for panics, and assert!(result.is_err()) can be used to assert errors. #[ignore] ignores
// the test by default.
#[test]
fn one_add_two() {
  let result = add(1, 2);
  assert_eq!(result, 3);
}
```

```rust title="tests/integration.rs"
use rust_demo::m::pub_c::*;

mod common;

#[test]
fn one_add_two() {
  common::setup();
  let result = add(1, 2);
  assert_eq!(result, 3);
}
```

```rust title="tests/common/mod.rs"
pub fn setup() {
  println!("Setup...");
}
```

```bash
cargo test
# Output
#Running unittests src/lib.rs (target/debug/deps/rust_demo-b83e4a4ab5a8f078)
#running 1 test
#test m::pub_c::tests::one_add_two ... ok
#test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
#Running unittests src/bin/mod_demo.rs (target/debug/deps/mod_demo-e6012ef7a0f1fbb0)
#running 0 tests
#test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
#Running unittests src/main.rs (target/debug/deps/rust_demo-c920cd48ebcb46a7)
#running 0 tests
#test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
#Running tests/integration.rs (target/debug/deps/integration-3d2dc63dce4d1e55)
#running 1 test
#test one_add_two ... ok
#test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
#Doc-tests rust_demo
#running 0 tests
#test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

# Run one by one
cargo test -- --test-threads=1
# By default, stdout of successful tests won't be displayed.
cargo test -- --show-output
# Tests whose names contain "add". Note that module names are also regarded as part of test names.
cargo test add
# Only ignored
cargo test -- --ignored
# All including ignored
cargo test -- --include-ignored
# Integration test file: tests/integration.rs
cargo test --test integration
```
