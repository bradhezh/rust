---
title: 2.2.1. Structs and Enums
---

Structs and enums are basic user-defined types in Rust, and both can have associated functions (methods). Note that they are nominal rather than structural. Unlike traditional enums with only constant values, Rust enums can also have different structs as variants, which can be matched and destructured via `match` and patterns. In Rust, enums serve as an algebraic type with flexible structures, similar to generics but restricted to a closed set of variants.

Types follow move semantics by default. Structs/enums are also regarded as the owner of heap values held by their fields. Note that for move semantics, even if all fields follow copy semantics, moved structs/enums are still invalidated, even though there is no heap value to drop or transfer ownership of. Fields following move semantics can be moved out separately, resulting in a partially moved struct/enum, which itself becomes invalid, while its remaining fields stay valid. Structs/enums can implement `Copy` only if all fields implement `Copy`, but note that mutable references and heap-holding types typically cannot implement `Copy`. Structs/enums can implement `Drop`, which disables partial moving.

Structs/enums with reference fields need to be generic over lifetime parameters for the compiler to know that they contain references under specified lifetime relationships. Meanwhile, field reference lifetimes extend at least to the last use of the struct/enum. Generic lifetimes are therefore instantiated based on the struct/enum usage and lifetime relationships.

### Structs

```rust title="Structs"
#[derive(Debug)]
struct Label {
  _text: String,
  width: u32,
  height: u32,
}

// There can be multiple impl blocks for one type.
impl Label {
  // Associated functions. `Self` is an alias of the type.

  fn new(text: &str, width: u32, height: u32) -> Self {
    Self {
      _text: String::from(text),
      width,
      height,
    }
  }

  // Methods
  // &self: `self: &Self`
  // &mut self: `self: &mut Self`
  // self: `self: Self`
  fn size(&self) -> u32 {
    // Auto-deref for field access
    self.width * self.height
  }
}

/* Copy (implementing Copy) */
#[derive(Debug, Clone, Copy)]
/* Move (by default)
#[derive(Debug)]
*/
// Tuple struct
struct Pos(i32, i32);

// Unit-like struct without any field but can implement traits.
struct AlwaysEqual;

fn structs() {
  let _u = AlwaysEqual;

  let pos1 = Pos(1, 1);
  /* Copy (Always), equivalent to
  let _x = pos1.0;
  let _y = pos1.1;
  */
  let Pos(_x, _y) = pos1;
  // Copy (implementing Copy)
  // Move (by default): pos1 invalidated
  let mut pos2 = pos1;
  pos2.0 = 2;
  pos2.1 = 2;
  //Pos(2, 2)
  println!("{pos2:?}");
  // Copy: Pos(1, 1)
  /* Move: pos1 is invalid. Error: borrow of moved value: pos1 */
  println!("{pos1:?}");

  let mut label1 = Label::new("Label 1", 100, 10);
  let label2 = Label::new("Label 2", 200, 20);
  //Label { _text: "Label 1", width: 100, height: 10 }
  println!("{label1:?}");
  /* Move: label2 (label2._text) invalidated, "Label 1" dropped */
  label1 = label2;
  /* Or (Partial Move)
  label1._text = label2._text;
  // Or (Partial Move with Copy for others)
  label1 = Label { ..label2 };
  */
  // label1 is the owner of "Label 2".
  // Move or Partial Move with Copy for others: Label { _text: "Label 2", width: 200, height: 20 }
  // Partial Move only: Label { _text: "Label 2", width: 100, height: 10 }
  println!("{label1:?}");
  /* label2 (label2._text) is invalid. Error: borrow of (partially) moved value: label2
  println!("{label2:?}");
  println!("{}", label2._text);
  // Partial Move: Other fields remain valid.
  println!("{}, {}", label2.width, label2.height);
  */

  // Auto-ref/deref for method calls
  //4000, 4000
  println!("{}, {}", label1.size(), Label::size(&label1));
} // label1 drops "Label 2" right before it goes out of scope.
```

### Struct Reference Lifetimes

```rust title="Struct Reference Lifetimes"
#[derive(Debug)]
struct Ref<'a> {
  _s: &'a str,
}
/* Error: missing lifetime specifier
struct Ref {
  s: &str,
}
*/

// '_ as the elided lifetime, inferred to the same lifetime as the only input.
/* If the input is a mutable reference, it'll be reborrowed by `s` as an immutable one. */
fn new_ref(s: &str) -> Ref<'_> {
/* If the input is a mutable reference, it'll be reborrowed by `s` as a mutable one.
fn new_ref(s: &mut str) -> Ref<'_> {
*/
  Ref { _s: s }
}

fn struct_ref_lifetime() {
  let mut s = String::from("hello");
  let r1 = &mut s;
  /* For lifetime checking, r2 is treated as an immutable/mutable reborrow from r1 accordingly. */
  let r2 = new_ref(r1);
  /* The original blocked
  r1.push_str(", world");
  */
  /* If r1 is reborrowed by the param as a mutable one, this will also be blocked. */
  //hello
  println!("{r1}");
  /* Without Reborrow, this violates aliasing rules.
  let r2 = &s;
  */
  /* r1 remains alive as long as r2 remains alive.
  let s1 = s;
  */
  //Ref { _s: "hello" }
  println!("{r2:?}");
  /* The original resumed */
  //hello
  println!("{r1}");
}
```

### Enums

```rust title="Enums"
#[derive(Debug)]
enum Message<'a> {
  // Unit struct
  Quit,
  // Struct
  Pos { x: i32, y: i32 },
  // Tuple structs
  Text(String),
  MutRef(&'a mut String),
}

impl<'a> Message<'a> {
  fn foo(&mut self) {
    match self {
      Message::Quit => println!("Quit"),
      Message::Pos { x, y } => println!("Pos: {x}, {y}"),
      /* Note that "matching on a reference type with a non-reference pattern implicitly borrows the
       * contents", so don't use `ref` here as Explicit Borrow. */
      Message::Text(s) => println!("Text: {s}"),
      /* Or use a reference pattern without Implicit Borrow, and therefore `ref` should be used here
       * for Explicit Borrow to avoid Move for String.
      &mut Message::Text(ref s) => println!("Text: {s}"),
      */
      /* Note that MutRef(&'a mut String) serves as the pattern source, not the typed slot for `s`
       * here, which still "implicitly borrows the contents", resulting in `&mut &mut String`, which
       * still works here due to auto-deref. */
      Message::MutRef(s) => {
      /* Or a reference pattern with Explicit Borrow to avoid Move for mutable references, `ref mut`
       * here still results in `&mut &mut String`.
      &mut Message::MutRef(ref mut s) => {
      */
        s.push_str(", world");
        println!("MutRef: {s}");
      }
    }
  }
}

fn enums() {
  let mut quit = Message::Quit;
  let mut pos = Message::Pos { x: 1, y: 2 };
  let mut text = Message::Text(String::from("hello"));
  let mut s = String::from("hello");
  let mut mut_ref = Message::MutRef(&mut s);
  //Quit
  quit.foo();
  //Pos: 1, 2
  pos.foo();
  //Text: hello
  text.foo();
  //Text("hello")
  println!("{text:?}");
  //MutRef: hello, world
  mut_ref.foo();
  //MutRef("hello, world")
  println!("{mut_ref:?}");
  //hello, world
  println!("{s}");
}
```

With enums supporting variants, `match` supports structural branching in addition to value-based branching. Additionally, Rust provides `if let` and `let...else` as syntax sugar for `match` to pick only one pattern of values. For example, Rust does not support null values directly, while the standard library provides the `Option<T>` enum for values that may be something (`Some(T)`) or nothing (`None`). Missing (`None`) values can be conveniently filtered out via `let...else`. Note that to opt into copy semantics, generic types such as `Option<T>` typically implement `Copy` under the `T: Copy` bound, which the `#[derive(Clone, Copy)]` annotation automatically applies. Consequently, `Option<i32>` and `Option<&String>` follow copy semantics, whereas `Option<String>` and `Option<&mut String>` fall back to move semantics.

### `Option<T>`

```rust title="Option<T>"
/*
enum Option<T> {
  Some(T),
  None,
}
*/

use std::fmt::Debug;

fn op_on_nullable<T: Debug>(x: Option<T>, i: i32) {
  /* Equivalent to
  let x = match x {
    Some(v) => v,
    None => return,
  };
  */
  let Some(x) = x else {
    return;
  };
  /* Or
  if let Some(x) = x {
    ...
  }
  */

  // Value-based
  match i {
    0 => println!("{x:?} and ZERO"),
    10 => println!("{x:?} and ten"),
    /* Equivalent to
    _ => println!("{x:?} and {i}"),
    */
    other => println!("{x:?} and {other}"),
    /* Do nothing
    _ => (),
    */
  }
}

fn options() {
  let null: Option<i32> = None;
  let five = Some(5);
  let a = Some('a');
  let s = String::from("hello");
  /* Borrow */
  let hello = Some(&s);
  /* Move
  let hello = Some(s);
  */
  // All Copy
  op_on_nullable(null, 0);
  //5 and ZERO
  op_on_nullable(five, 0);
  //'a' and ten
  op_on_nullable(a, 10);
  // Borrow: Copy for Option<&String>, Move for Option<&mut String>
  // Move: Move for Option<String>
  //"hello" and 1
  op_on_nullable(hello, 1);
  //None, Some(5), Some('a')
  println!("{null:?}, {five:?}, {a:?}");
  // Copy: Some("hello"), hello
  /* Move: Error */
  println!("{hello:?}, {s}");
}
```

In Rust, there are common patterns for wrappers (of type `W<T>`, e.g. `Option<T>`) with inner payload values (of type `T`), including projection methods, materialisation methods, swapping methods, and direct extractors.

Typically, `as_ref`/`as_mut` projects `W<T>` to `W<&T>`/`W<&mut T>`, while `as_deref`/`as_deref_mut` projects `W<T>` to `W<&D>`/`W<&mut D>` under the `T: Deref<Target = D>`/`T: DerefMut` bound. For example, since `String` implements `Deref<Target = str>`/`DerefMut`, `Option<String>::as_deref()`/`Option<String>::as_deref_mut()` returns `Option<&str>`/`Option<&mut str>`. Additionally, `W<&mut T>` can be downgraded to `W<&T>` via `as_deref` since `&mut T` implements `Deref<Target = T>`. In contrast, `&T` does not implement `DerefMut`, preventing `W<&T>` from being upgraded to `W<&mut T>`. For example, `Option<&mut i32>::as_deref()` returns `Option<&i32>`. Projection methods take `&self`/`&mut self` without ownership and return the new wrapper by value. Note the difference between projection methods and the `AsRef<T>`/`AsMut<T>` trait, which allows types to act as references. For example, `String` implements `AsRef<str>`/`AsMut<str>` with `as_ref`/`as_mut` returning `&str`/`&mut str`, whereas `Option<T>::as_ref`/`Option<T>::as_mut` returns `Option<&T>`/`Option<&mut T>`.

Materialisation methods include `copied` (under `T: Copy`) and `cloned` (under `T: Clone`), which copy or clone the referenced payload from `W<&T>`/`W<&mut T>` into `W<T>`, returning the new wrapper by value. Note that they take `self` with ownership, moving it if it follows move semantics. For example, `Option<&mut i32>::copied()` moves the original, whereas `Option<&mut i32>::as_deref().copied()` avoids moving it.

Swapping methods include `replace` and `take`. While `replace` swaps the payload with a new value, `take` swaps it with a default/empty state — `W: Default` (e.g. `Option::None`) or `T: Default` for `Cell<T>` and `RefCell<T>`. Note that swapping methods take the wrapper by reference without ownership, implying that they can operate on borrowed data behind references, potentially involving moving it while with swapping semantics to keep ownership correct. They usually take `&mut self` and return a new wrapper by value, whereas for `Cell<T>` and `RefCell<T>`, they take `&self` and return the payload by value.

Direct extractors return the payload by value or by reference. The `unwrap` method takes `self` (with ownership) and returns `T` (by value), panicking if the wrapper is in an empty or unsuccessful state. In contrast, `get_or_insert` takes `&mut self` and returns `&mut T`, inserting a payload only when the wrapper is in an empty state such as `Option::None`.

### Wrapper Patterns

```rust title="Wrapper Patterns"
fn wrapper() {
  //Type: Option<String>
  let mut w = Some(String::from("hello"));
  //Type: Option<&mut String>
  let p = w.as_mut();
  //Type: &mut String
  let v = p.unwrap();
  v.push_str(", world!");
  //Type: Option<&String>
  let p = w.as_ref();
  //Some("hello, world!")
  println!("{p:?}");
  //Type: Option<&mut str>
  let p = w.as_deref_mut();
  //Type: &mut str
  let v = p.unwrap();
  v[..1].make_ascii_uppercase();
  //Type: Option<&str>
  let p = w.as_deref();
  //Some("Hello, world!")
  println!("{p:?}");

  //Type: Option<i32>
  let mut w = Some(5);
  //Type: Option<&mut i32>
  let p1 = w.as_mut();
  /* Downgrade */
  //Type: Option<&i32>
  let p2 = p1.as_deref();
  //Type: Option<i32>
  let m = p2.copied();
  /* Move for Option<&mut i32>
  let m = p1.copied();
  */
  //Type: &mut i32
  let v = p1.unwrap();
  // Don't use p1 and p2 any more since p1 is moved (unwrapped) and p2 borrows from p1.
  *v += 1;
  //Some(5), Some(6)
  println!("{m:?}, {w:?}");

  let mut w = None;
  //None, Some(1)
  println!("{:?}, {w:?}", w.replace(1));
  //Some(1), None
  println!("{:?}, {w:?}", w.take());
  //1
  println!("{:?}", w.get_or_insert(1));
  //Some(1)
  println!("{w:?}");
}
```
