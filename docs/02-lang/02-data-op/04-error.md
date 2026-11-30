---
title: 2.2.4. Error Handling
---

Errors can be edge situations that programs could handle with corresponding logic, or bugs that should be exposed and fixed in code during development. While edge situations might also be unrecoverable and programs therefore simply panic for them via `panic!`, bugs should always cause panics. Note that Rust distinguishes between panicking and aborting. By default, it cleans up the stack back through each function call for panics, referred to as unwinding, whereas aborting terminates the process immediately without clean-up.

```bash
# Display the call stack for panics
RUST_BACKTRACE=1 cargo run
```

```toml title="Cargo.toml"
...
[profile.release]
# Abort immediately without unwinding
panic = "abort"
...
```

The standard library provides the `Result<T, E>` enum for recoverable error handling, while `Err` variants can also trigger panics, e.g. `Err(e).unwrap()` and `Err(e).expect("msg")`. The `?` operator can be used to handle `Result<T, E>` in a `try...catch`-like way, evaluated to the value in the `Ok` variant but returning the `Err` variant early from the enclosing function.

In fact, `?` is applicable to types implementing the `Try` trait, while enclosing functions must return types implementing the `FromResidual` trait to build return values from the residual (e.g. `Result<Infallible, E>`). Both `Result<T, E>` and `Option<T>` implement `Try` and `FromResidual`, and they can be converted to each other via the `ok` or `ok_or(err)` method. While for `Option<T>`, `FromResidual<Option<Infallible>>::from_residual()` simply returns `Option::None`, `FromResidual` for `Result<T, E>` can build function returns from different residual types. Indeed, `Result<T, E>` implements `FromResidual<Result<Infallible, E1>> where E: From<E1>`, meaning that if `E` implements `From<E1>`, `?` can build function returns of `Result<T, E>` from residual `E1`. For the same error type, there is a blanket `From<E>` implementation for `E` returning itself.

Custom errors typically implement the `Error` trait, along with both `Display` and `Debug`. They can also implement `From<E>` to support `?` to convert `E` to custom errors for function returns. As `Error` trait pointers, `Box<dyn Error>` implements `From<E>` under the `E: Error` trait bound to box errors, allowing `?` to convert any error implementing `Error` to `Result<T, Box<dyn Error>>` for function returns.

In Rust, the `main` function must return a type implementing the `Termination` trait, whose `report` method is called right after `main` returns, translating the return value into an exit code for the operating system. The implementation for the unit type (`()`) always reports `ExitCode::SUCCESS` (0). Additionally, `Result<T, E>` implements `Termination` under trait bounds `T: Termination` and `E: Debug`, reporting `T::report()` for `Ok`, or `ExitCode::FAILURE` (1) for `Err` with its `Debug` format printed to `stderr`. Based on this, `Result<(), Box<dyn Error>>` typically serves as the return type for error handling in `main`.

For debugging, `assert!` and `debug_assert!` call `panic!` if the assertion fails. The `debug_assert!` macro is especially useful because it is only enabled in debug builds by default, without overheads in optimised release builds.

### Error Handling Mechanics

```rust title="Error Handling Mechanics"
use std::error::Error;
use std::fmt::{self, Display, Formatter};
use std::fs::File;
use std::io::{self, Read};

/*
enum Result<T, E> {
  Ok(T),
  Err(E),
}
*/

#[derive(Debug)]
enum UserError {
  Io(io::Error),
  Invalid(String),
}

impl Display for UserError {
  fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
    match self {
      UserError::Io(_) => write!(f, "I/O Error"),
      UserError::Invalid(s) => write!(f, "Invalid user: {s}"),
    }
  }
}

impl Error for UserError {
  // Chain the underlying error
  fn source(&self) -> Option<&(dyn Error + 'static)> {
    match self {
      UserError::Io(e) => Some(e),
      UserError::Invalid(_) => None,
    }
  }
}

impl From<io::Error> for UserError {
  fn from(value: io::Error) -> Self {
    UserError::Io(value)
  }
}

fn user(file: &str) -> Result<String, UserError> {
  /* Equivalent to
  let mut file = match File::open(file) {
    Ok(f) => f,
    Err(e) => return Err(UserError::Io(e)),
  };
  let mut user = String::new();
  match file.read_to_string(&mut user) {
    Err(e) => return Err(UserError::Io(e)),
    _ => (),
  };
  */
  let mut user = String::new();
  File::open(file)?.read_to_string(&mut user)?;

  /* In place
  let trimmed = user.trim();
  let start = trimmed.as_ptr() as usize - user.as_ptr() as usize;
  user.truncate(start + trimmed.len());
  user.drain(..start);
  */
  let user = user.trim().to_owned();
  if user.is_empty() {
    return Err(UserError::Invalid(user));
  }
  Ok(user)
}

fn user_no_err(file: &str) -> Option<String> {
  user(file).ok()
}

pub fn run(file: &str) {
  debug_assert!(!file.trim().is_empty());

  /* Equivalent to
  let user = match user(file) {
    Ok(s) => s,
    Err(e) => panic!("{e:?}"),
  };
  */
  let user = user(file).unwrap();
  /* Or
  let user = user(file).expect("Failed to get the user");
  */
  println!("{user}");

  let Some(user) = user_no_err(file) else {
    return;
  };
  println!("{user}");
}
```

The `thiserror` crate is commonly used to generate boilerplate code for custom errors.

### `thiserror`

```bash
cargo add thiserror
```

```rust title="thiserror"
use thiserror::Error;

#[derive(Debug, Error)]
enum UserError {
  #[error("I/O Error")]
  // #[from] for both Error::source and From::from
  Io(#[from] io::Error),

  #[error("Invalid user: {0}")]
  Invalid(String),
}
```

The `anyhow` crate provides `anyhow::Error` as a universal wrapper similar to `Box<dyn Error>`. Additionally, it implements the `Context` trait for `Result<T, E>` where `E: Error` to wrap errors in new layers instead of custom errors, and provides macros such as `anyhow!`, `bail!`, and `ensure!` to create or return ad-hoc `anyhow::Error`. Based on this, `anyhow` supports typical error handling without needing custom errors, unless callers need to match errors with corresponding logic for specific variants (e.g. creating a default user for `UserError::Invalid`). Library APIs can use custom errors instead of forcing downstream users into specific error handling crates. Moreover, `anyhow::Error` prints a multi-line "Caused by:" format for `Debug`, meaning that `unwrap`, `expect`, and `Termination` for `anyhow::Result<T>` (`Result<T, anyhow::Error>`) all report this clearer format. Indeed, it implements `Debug` by formatting each error with `Display` back through the `Error::source` chain.

### `anyhow`

```bash
cargo add anyhow
```

```rust title="anyhow"
use anyhow::{self, Context, bail};

fn user_anyhow(file: &str) -> anyhow::Result<String> {
  let user = user(file).with_context(|| format!("Failed to get the user from file '{file}'"))?;
  if user.starts_with(|c: char| c.is_ascii_digit()) {
    bail!("Username shouldn't start with digits: {user}");
  }
  anyhow::Ok(user)
}

pub fn run(file: &str) {
  debug_assert!(!file.trim().is_empty());
  let user = user_anyhow(file).unwrap();
  println!("{user}");
}
```
