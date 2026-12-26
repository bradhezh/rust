---
title: 2.2.6. Closures
---

Functions can access variables not only in their execution contexts, but also in their definition contexts. The execution context of a function refers to its call stack, which survives during the function execution. If functions are defined globally, the global definition context corresponds to the static area, which survives throughout the program lifecycle. However, if functions are defined within other functions, the definition context, corresponding to the enclosing function execution context, no longer survives after that enclosing function returns. For inner functions to run independently, languages need to provide mechanics to keep required variables from the enclosing function execution context surviving on the heap.

There are reasons for functions being defined within other functions while running outside. In asynchronous operations and algorithms such as iteration, callbacks often serve as part of a cohesive piece of logic. Defining them separately breaks business logic into fragments and requires manual data plumbing between their execution contexts, which is poor design. In async I/O, callbacks as subsequent partial logic will be called sometime later with its own execution context while previous ones no longer survive.

Modern languages support closures as a special kind of function that can be defined in any context while running independently of the definition context. In interpreted languages with value-based typing and GC, such as JavaScript, parameters and local variables are contained in the environment record on the heap and a closure (inner function) references its definition environment. As long as closures remain reachable, all definition environments remain reachable and surviving, even if corresponding execution contexts have popped out of the stack. In compiled languages with GC such as Java and C#, data on the stack can be boxed onto the heap while GC can keep them surviving when closures remain reachable.

In Rust, async programming uses futures as state machines instead of closures as async callbacks. For synchronous operations, closures run in the same execution context as the enclosing function. Closures can still run asynchronously with the enclosing functions, such as running in a different thread via `thread::spawn(f)`, which boxes the closure from the stack onto the heap.

Under the hood, a closure is a struct with captured variable fields and implementing the `Fn`, `FnMut`, and/or `FnOnce` traits with the `Fn: FnMut: FnOnce` relationship, according to how captured variables are used in the closure.

If a captured variable is only read in a closure, the struct stores an immutable reference to it. If it is written, the struct stores a mutable reference to it. If it is moved in a closure, the struct moves it to take ownership. Additionally, closures can be specified with `move` for the struct to always capture variables by value, no matter how they are used. Note that the struct type of a closure is anonymous so that programmers cannot implement `Copy` for it. Therefore the compiler implicitly implements `Copy` (`Clone`) for any closure if its fields all qualify.

Based on this, for running, closures moving captured variables need to move the struct to take ownership, so they can only implement `FnOnce` (`FnOnce::call_once(self, ...)`) to be called only once, following move semantics regardless of the `move` specifier. Otherwise, closures writing captured variables need a mutable reference to the struct, so they can implement `FnMut` (`FnMut::call_mut(&mut self, ...)`) to be called multiple times sequentially. If not specified with `move`, `FnMut` closures follow move semantics. Closures only reading captured variables only need an immutable reference to the struct, so only they can implement `Fn` (`Fn::call(&self, ...)`) to be called multiple times concurrently. If not specified with `move`, `Fn` closures follow copy semantics. Note that closures implement `Fn`/`FnMut`/`FnOnce` based on how they use captured variables, no matter how those variables are captured. Even if captured variables are moved into a closure struct at creation, the closure can still be called multiple times as long as it does not move captured variables out of the struct when running.

Note that there is no GC in Rust, while all rules of ownership, borrowing, and lifetimes still apply. For example, `thread::spawn(f)` requires `f` to be `F: FnOnce() -> T` and `F: Send + 'static`, typically requiring closures to be specified with `move` to capture variables by value instead of by reference (to the call stack that potentially no longer survives).

Furthermore, when closures serve as function parameters, the input and output reference lifetimes of the closure typically have no relationship with the input and output reference lifetimes of the function. Although they can be tied in specific cases, by default, the former relies on how that closure is used in that function, while the latter relies on how that function will be used in its caller.

When lifetime parameters for closure inputs and outputs are not tied to outer lifetime specifiers, trait bounds on those closure types should be higher-ranked. The compiler applies `for<'a>` to closure trait bounds for elided lifetimes. For example, `F: Fn(&i32) -> &i32` implicitly becomes `F: for<'a> Fn(&'a i32) -> &'a i32`, while `F: Fn(&i32, &i32)` implicitly becomes `F: for<'a, 'b> Fn(&'a i32, &'b i32)`. Note that the compiler does not implicitly apply `for<'a>` to closure trait bounds with explicit lifetime parameters. On the other hand, with higher-ranked trait bounds on closure types for function parameters, inline closures in function calls can be inferred as working for any possible lifetime based on the bound. However, without that bound context, closures need to be explicitly specified with `for<'a>` to declare `'a` independent of any outer lifetime specifier, such as `let f = for<'a> |x: &'a i32| -> &'a i32 { x };`. Note that this requires nightly `#![feature(closure_lifetime_binder)]`.

### Closures

```rust title="Closures"
fn closure() {
  /* x: String */
  let x = String::from("hello");
  /* x: i32
  let x = 5;
  */
  /* `x: String`: Moved
   *  Capture by value: `f` with String follows move semantics.
   *  Type: impl FnOnce()
   * `x: i32`: Read
   *  Capture by reference: `f` with an immutable reference follows copy semantics.
   *  Type: impl Fn() */
  let f = || drop(x);
  /* Capture by value (`x: i32`: `f` with i32 still follows copy semantics)
  let f = move || drop(x);
  */
  // `x: String`: 24
  // `x: i32`
  //  Capture by reference: 8
  //  Capture by value: 4
  println!("{}", size_of_val(&f));
  /* `x: String`: Moved, Error
  // `x: i32`: 5
  println!("{x}");
  */
  /* `x: String`: Move `f`
  // `x: i32`: Copy `f`
  let _f = f;
  */
  // `x: String`: Error if `f` moved
  f();

  let s = String::from("hello");
  // Read, `f` implements `Fn`.
  //Type: impl Fn()
  /* Capture by reference: `f` with an immutable reference follows copy semantics. */
  let f = || println!("{s}");
  /* Capture by value: `f` with String follows move semantics.
  let f = move || println!("{s}");
  */
  // Capture by reference: hello
  /* Capture by value: Moved, Error */
  println!("{s}");
  // Capture by reference: Copy `f`
  /* Capture by value: Move `f` */
  let _f = f;
  // Capture by value: Error if `f` moved
  //hello
  f();
}
```

### Closures Running Asynchronously

```rust title="Closures Running Asynchronously"
use std::{thread, time::Duration};

fn run_async() {
  let mut i = 5;
  /* To capture a reference itself by value
  let r = &mut i;
  */
  let mut f = move || {
    /* `i` is captured by value, no reference to the stack. */
    i += 1;
    println!("Closure: {i}");
    /* Although `r` itself is captured by value, it still references `i` on the stack.
    *r += 1;
    println!("Closure: {r}");
    */
  };
  // Run sync
  //Closure: 6
  f();
  // Run async
  // Capture `i`: Closure: 7
  /* Capture `r`: 'static unsatisfied, Error */
  thread::spawn(f);
  thread::sleep(Duration::from_millis(5));
  // Capture `i`: Main: 5
  // Capture `r`: Main: 6
  println!("Main: {i}");
}
```

### Input and Output Reference Lifetimes of Closures

```rust title="Input and Output Reference Lifetimes of Closures"
/* Auto-inferred as `fn foo<F: for<'a> Fn(&'a i32) -> &'a i32>(f: F)` */
fn foo<F: Fn(&i32) -> &i32>(f: F) {
/* No implicit for<'a> for explicit lifetime params
fn foo<F: for<'a, 'b> Fn(&'a i32, &'b i32) -> &'a i32>(f: F) {
*/
  let x = 5;
  println!("{}", f(&x));
  /* For explicit lifetime params and for<'a>
  let y = 0;
  println!("{}", f(&x, &y));
  */
}

fn lifetime() {
  /* Require nightly #![feature(closure_lifetime_binder)]
  let f = for<'a> |x: &'a i32| -> &'a i32 { x };
  foo(f);
  */
  //5
  /* Auto-inferred from the bound as for<'a> */
  foo(|x: &i32| x);
  /* For explicit lifetime params and for<'a>
  foo(|x: &i32, _y: &i32| x);
  */
}
```
