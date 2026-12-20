---
title: 2.1.2. Ownership and Borrowing
---

Traditionally, smart pointers themselves are variables on the stack or static area, but the actual data resides on the heap, which can be understood as the real value of the variable, merely referenced via a pointer. This perspective shifts heap management away from pointer operations controlled by programmers toward value semantics managed by the compiler.

Beneath the surface, Rust variables holding heap values operate similarly to unique smart pointers. As the sole owner, a variable deallocates its heap value via its `drop` method, which the compiler calls right before the variable goes out of scope. For assignment (including passing parameters), the compiler bitwise-copies the pointer on the stack to perform a shallow copy. Furthermore, it invalidates the original owner and drops any previous heap value held by the subsequent owner to ensure move semantics. Additionally, safe Rust relies on standard library types to hold heap values, such as `String` and `Box<T>`, which already implement the `Drop` trait (where `drop` is defined), whereas raw heap data can only be managed in unsafe Rust. Ultimately, this model is entirely enforced by the compiler and standard library within safe Rust.

The compiler uses move semantics by default for assignment, which transfers ownership to ensure that any heap value can have only one owner at any time and heap values without any owner are dropped right away. This is essential for variables holding heap values, but unnecessary for simple static or stack data. Types can implement the `Copy` trait to opt into copy semantics, including all scalars, as well as arrays and tuples if all their constituent types implement `Copy`. While no type can implement both `Copy` and `Drop`, any type can implement the `Clone` trait as an explicit duplication mechanism that can perform custom logic. For example, types holding heap values can implement `Clone` to perform a deep copy on the heap, whereas any type implementing `Copy` must implement `Clone` as a bound, typically with identical behaviour. In fact, there is no method defined in `Copy` since it always performs a bitwise copy. Similarly, `Drop::drop` can never be explicitly called, while the standard library provides the `drop` function simply as `pub fn drop<T>(_x: T) {}`, which works on any type `T` even if it implements `Copy`.

Each assignment causing an ownership transfer would result in verbose code. Rust provides references for borrowing without taking ownership. References act as pointers or fat pointers with specialised structures for referenced data. They can point to stack or static variables such as `&i32` and `&[i32; 5]`, or variables holding heap values such as `&String`. Furthermore, They can point to values such as strings or arrays, possibly via slicing, regardless of whether those values reside on the heap, the stack, or the static area. References to stack array values can be of type `&[T; length]`, or `&[T]` for array slices because slices are fat pointers with lengths determined at runtime. String slices and variables with static string values are both `&str` references, which are also fat pointers. Rust provides slices to avoid floating indexes lacking data validity guarantees. The compiler ensures data validity while there are still references to it to be used. For example, the compiler prevents moving from variables with references to be used.

Move semantics might seem unnecessary for references since they do not take ownership, and immutable references do implement `Copy`. However, Rust disallows any mutable reference to be used simultaneously with any other reference to the same data to prevent data races. Consequently, mutable references still follow move semantics only to invalidate the original to ensure that any data can have only one mutable reference to be used. Note that for move semantics here, there is no heap value to drop or transfer ownership of. Again, invalidating the original for each mutable reference assignment would cause verbose code. Similarly to borrowing other than assignment, Rust provides reborrowing from references other than reference assignment. Via `&*original` or `&mut *original`, it borrows the referenced data again but temporarily restricts the original until the reborrow is no longer used. Specifically, a mutable reborrow completely blocks the original, while an immutable reborrow blocks only mutation, aligning with the rule for simultaneous references.

Moreover, the compiler implicitly uses reborrowing when assigning mutable references to typed slots, such as parameters, returns, or via type annotations, which is convenient for calling functions with mutable references. Implicit immutable reborrowing also enables mutability coercion from mutable references to immutable ones. Typed slots where the compiler can apply type coercion are referred to as coercion sites.

The compiler also applies deref coercion for types implementing the `Deref`/`DerefMut` trait. If `T` implements `Deref<Target = D>`/`DerefMut`, `&T`/`&mut T` can be coerced to `&D`/`&mut D`. For example, `&String`/`&mut String` can be coerced to `&str`/`&mut str` because `String` implements `Deref<Target = str>`/`DerefMut`. The compiler also supports the dereference operator `*` on types implementing `Deref`/`DerefMut` by desugaring `*x` into `*(Deref::deref(&x))`/`*(DerefMut::deref_mut(&mut x))`. Note that although `&T`/`&mut T` implements `Deref<Target = T>` and `&mut T` also implements `DerefMut`, `*` on built-in references is performed directly instead of via `Deref`/`DerefMut`. Via recursion, any chain of references like `&&&&&T`/`&&mut &&mut T` can be coerced to `&T`, and mutable reference chains like `&mut &mut &mut T` can be coerced to `&mut T`.

Additionally, the compiler implicitly applies referencing or dereferencing for method calls, referred to as auto-ref/deref, but note that references are not aliases for referenced data.

Compared to borrowing data by reference, both move and copy semantics pass data (including references themselves rather than referenced data) by value. Borrowed data can be copied when possible but never be moved, while passing data by value always takes ownership. For example, `pub fn drop<T>(_x: T) {}` passes data of any type by value to take ownership and drop it right away.

Similarly to the ownership model, the compiler ensures borrowing and reborrowing safety. Based on this, Rust provides a clear, predictable memory management model that guarantees memory and concurrency safety with minimal runtime cost.

### Ownership

```rust title="Ownership"
fn ownership() {
  // Variables holding heap values
  let mut s1 = String::from("hello");
  let s2 = String::from("world");
  //hello
  println!("{s1}");
  // Move: s2 is invalidated as the original owner of "world", whose subsequent owner is s1, whose
  // previous heap value "hello" is dropped.
  s1 = s2;
  //world
  println!("{s1}");
  /* s2 is invalid. Error: borrow of moved value: s2
  println!("{s2}");
  */

  // Stack variables
  let a = (0, 'a');
  // Copy
  let mut b = a;
  b.1 = 'b';
  //(0, 'a'), (0, 'b')
  println!("{a:?}, {b:?}");
} // s1 drops "world" right before it goes out of scope.
```

### References

```rust title="References"
fn borrow() {
  let s = String::from("hello");
  // Borrow: Without taking ownership
  refs(&s);
  //hello
  println!("{s}");
}

static G_VAR: i32 = 5;

// The arg can also be &String due to deref coercion.
fn refs(s: &str) {
  // Point to a static variable (&i32)
  let r = &G_VAR;
  //5
  println!("{r}");

  let mut s = String::from(s);
  // Point to a heap string value (&mut str)
  let r1 = &mut s[..1];
  // Auto-ref/deref for method calls
  r1.make_ascii_uppercase();
  // Point to a variable holding a heap value (&String)
  let r1 = &s;
  /* Still with reference r1 to be used, Error: cannot move out of `s` because it is borrowed
  let s1 = s;
  */
  // Point to a static string value (&str)
  /* Variables being mutable means their values can be changed, while references being mutable means
   * they should point to mutable data and can change its value. Static values aren't mutable.
   * Error: expected `&mut str`, found `&'static str`
  let r2: &mut str = "this world ";
  */
  let r2 = "this world ";
  // Point to a static string value (&str)
  let r2 = &r2[5..10];
  //Hello, world!
  println!("{r1}, {r2}!");

  let mut a = [1, 1];
  // Point to a stack array value (slice) (&mut [i32])
  let r1 = &mut a[..1];
  r1[0] = 0;
  // Point to a stack variable (&[i32; 2])
  let r1 = &a;
  // Point to a stack array value (&mut [i32; 4])
  let r2 = &mut [2, 2, 2, 2];
  r2[2] = 3;
  // Point to a stack array value (slice) (&[i32])
  let r2 = &r2[1..3];
  //[0, 1], [2, 3]
  println!("{r1:?}, {r2:?}");
}
```

### Reborrowing

```rust title="Reborrowing"
use std::io;

fn reborrow() {
  let mut i = 5;

  // Immutable references
  let r1 = &i;
  // Copy
  let r2 = r1;
  /* Error: cannot assign to `i` because it is borrowed
  i = 6;
  */
  //5, 5
  println!("{r1}, {r2}");
  // Simultaneous immutable references with immutable reborrows
  //5, 5, 5
  println!("{r1}, {r2}, {}", &*r2);
  /* Error: cannot borrow *r2 as mutable, as it is behind a `&` reference
  println!("{}", &mut *r2);
  */

  // Mutable references
  let r1 = &mut i;
  /* If r2 is to be used here, that mutable borrow r1 will fail with Error: cannot borrow `i` as
   * mutable because it is also borrowed as immutable.
  println!("{r2}");
  */
  // Move: r1 is invalidated as the original.
  let r2 = r1;
  *r2 = 6;
  //6
  println!("{r2}");
  // Immutable Reborrow: Mutation is blocked.
  /* Equivalent to Implicit Reborrow via the type annotation
  let r3: &i32 = r2;
  */
  let r3 = &*r2;
  /* Error: cannot assign to *r2 because it is borrowed
   *r2 = 7;
   */
  //6, 6
  println!("{r2}, {r3}");
  // Mutable Reborrow: r2 is blocked as the original.
  /* Equivalent to Implicit Reborrow via the type annotation
  let r3: &mut i32 = r2;
  */
  let r3 = &mut *r2;
  /* Error: cannot borrow r2 as immutable because it is also borrowed as mutable
  println!("{r2}");
  */
  /* Error: cannot assign to *r2 because it is borrowed
   *r2 = 7;
   */
  *r3 = 7;
  //7
  println!("{r3}");
  // Reborrow r3 is no longer used, and original r2 is resumed.
  *r2 = 8;
  //8
  println!("{r2}");
  /* r1 is invalid. Error: borrow of moved value: r1
  println!("{r1}");
  */

  let mut s = String::new();
  // Implicit Reborrow for passing params
  io::stdin().read_line(&mut s).expect("Failed to read line");
  // Resumed
  println!("{s}");
}
```
