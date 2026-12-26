---
title: 2.2.2. Traits
---

Instead of classes and inheritance, Rust provides traits, which support virtual functions. If `T` implements `Trait`, the compiler generates the vtable for the `T`-`Trait` pair once `T` is ever coerced to `dyn Trait` for dynamic binding. Note that `dyn Trait` is not a generic type, but rather an unsized type (`!Sized`) representing any type implementing `Trait`. For dynamic binding, implementation types with various sizes need to be accessed uniformly via pointers. Specifically, the compiler applies unsized coercion on references and smart pointers, such as from `&T` to `&dyn Trait` and from `Box<T>` to `Box<dyn Trait>`. The resulting trait pointer is a fat pointer with `dptr` pointing to the object and `vptr` pointing to the static `T`-`Trait` vtable. Furthermore, unsized coercion (dynamic binding) requires `Trait` to be dyn-compatible. For example, it can have neither generic methods nor associated functions without receivers, and methods can typically neither take nor return `Self` (whose size can be determined at compile time only for static binding).

A type can implement multiple traits, each with its own independent vtable, which is generated only for unsized coercion, without overheads if there is only static binding. Note that neither types nor traits support inheritance. While Rust allows supertraits, such as `trait Copy: Clone` and `trait DerefMut: Deref`, they simply act as syntactic sugar for trait bounds on `Self` (`trait Copy where Self: Clone` and `trait DerefMut where Self: Deref`). They remain distinct traits that a type must implement separately. Ultimately, composition over inheritance decouples interfaces from any data or states of implementation types, resolving the traditional tightly coupled is-a relationship into loosely coupled has-a/can-do relationships.

On the other hand, removing states frees interfaces from inheritance, which turns interfaces into closed modular contracts compared to overridable entangled base classes. Traits can therefore serve as bounds on generic types, providing type behaviour guarantees for generic logic without waiting for instantiation, which significantly improves generic programming ergonomics.

Generic types can implement traits, referred to as blanket implementations, where trait bounds on generic types can serve as type filter conditions, covering any types under the bound. For example, the standard library implements the `ToString` trait for `T` under the `T: Display + ?Sized` bound, allowing any types implementing the `Display` trait to be converted to `String`. Note that generic `T` implicitly carries the `T: Sized` bound by default, whereas `?Sized` (maybe sized) opts out of that default. Similarly, `impl<T: Copy> Copy for W<T>` conditionally implements `Copy` for `W<T>` only if `T` implements `Copy`.

Traits themselves can also be generic. Generic traits can be implemented with concrete or generic types as inputs. For example, `String` implements `AsRef<str>` and `AsRef<[u8]>` with concrete inputs, while `impl<T, U> From<Vec<U>> for W<T> where U: Into<T>` uses generic types as inputs. Additionally, traits can define type members, referred to as associated types, which can be associated with specified concrete or generic types by the implementation as outputs. For example, `Deref` defines an associated type `Target`, which is associated with `str` by `String` as `Deref<Target = str>`, while associated with `T` by `Box<T>` as `Deref<Target = T>`. Trait bounds like `T: Deref<Target = U>, U: Deref<Target = str> + ?Sized` or the equivalent `T: Deref<Target: Deref<Target = str>>` are also valid. Note that `Deref` defines `Target` as `type Target: ?Sized`.

Note that the compiler prioritises unsized coercion for the `&dyn Trait`/`&mut dyn Trait` site. Although `Box<T>` implements `Deref<Target = T>`/`DerefMut`, `&Box<dyn Trait>`/`&mut Box<dyn Trait>` cannot be coerced to `&dyn Trait`/`&mut dyn Trait` via deref coercion, while treated as `&T`/`&mut T` for unsized coercion requiring `T` (`Box<dyn Trait>`) to implement `Trait`. To coerce object/trait boxes to `&dyn Trait`/`&mut dyn Trait`, explicit deref can be used first like `&*b`/`&mut *b`. Alternatively, `Box<T>` implements `AsRef<T>`/`AsMut<T>` with `as_ref`/`as_mut` returning `&T`/`&mut T`, which can be used for the same effect (`Box<T>` -> `&T`/`&mut T` -> `&dyn Trait`/`&mut dyn Trait`, or `Box<dyn Trait>` -> `&dyn Trait`/`&mut dyn Trait`).

Traits can also be generic over lifetime parameters like `trait Trait<'a>` for references used in the trait to be tied to specified lifetimes. Additionally, lifetime specifiers can be used in trait bounds to require any reference contained within implementation types to outlive specified lifetimes. For example, `T: Trait + 'static` requires that `T` implements `Trait` and contains no non-static references.

Moreover, trait bounds can require trait lifetime parameters not to be tied to any outer lifetime specifiers, referred to as higher-ranked trait bounds. For example, `T: for<'a> Trait<'a>` requires `T` to implement `Trait<'a>` for any possible `'a`. Specifically, implementation types under higher-ranked trait bounds cannot be generic over the same lifetime parameter as the trait. For example, `impl<'a, 'b> Trait<'a> for Type<'b>` implements `Trait<'1>`, `Trait<'2>`, etc. for `Type<'b>`, which works no matter how `'a` and `'b` are instantiated. In contrast, `impl<'a> Trait<'a> for Type<'a>` implements `Trait<'1>` for `Type<'1>`, `Trait<'2>` for `Type<'2>`, etc., where `Type<'a>` needs to tie `'a` to an outer lifetime specifier and works only for that instantiated lifetime.

Decoupling interfaces from data implies that programs can potentially implement any trait for any type. To maintain coherence — guaranteeing at most one implementation per type-trait pair — Rust enforces the orphan rule, disallowing orphan implementations where neither the trait nor the type is defined in the current crate. However, `impl ForeignTrait<LocalType> for ForeignType` is allowed because `ForeignTrait<LocalType>` is distinct. Additionally, types annotated with `#[fundamental]`, such as `&T`, `&mut T`, and `Box<T>`, are transparent to the orphan rule. For example, `Box<MyStruct>` is treated as `MyStruct` for coherence checking.

### Traits for Dynamic Binding

```rust title="Traits for Dynamic Binding"
trait Speak {
  fn speak(&self);
}

struct Dog;

impl Speak for Dog {
  fn speak(&self) {
    println!("Woof!");
  }
}

struct Cat;

impl Speak for Cat {
  fn speak(&self) {
    println!("Meow!");
  }
}

fn converse(o: &dyn Speak) {
  o.speak();
}

fn dynamic() {
  let dog = Dog;
  let cat = Box::new(Cat);

  // &Dog -> &dyn Speak
  //Woof!
  converse(&dog);
  /* Error: the trait bound `Box<Cat>: Speak` is not satisfied
  converse(&cat);
  // Box<Cat> -> Box<dyn Speak + 'static>
  let speak: Box<dyn Speak> = cat;
  // Error: the trait bound `Box<dyn Speak>: Speak` is not satisfied
  converse(&speak);
  */
  // &*Box<Cat> -> &Cat -> &dyn Speak
  //Meow!
  converse(&*cat);
  // Box<Cat>::as_ref() -> &Cat -> &dyn Speak
  //Meow!
  converse(cat.as_ref());
}
```

### Common Traits

```rust title="Common Traits"
trait Drop {
  fn drop(&mut self);
}

trait Copy: Clone { }

trait Clone: Sized {
  fn clone(&self) -> Self;

  fn clone_from(&mut self, source: &Self) {
    *self = source.clone();
  }
}

// Auto-implemented for types whose size is determined at compile time
trait Sized { }

trait Deref {
  type Target: ?Sized;
  fn deref(&self) -> &Self::Target;
}

trait DerefMut: Deref {
  fn deref_mut(&mut self) -> &mut Self::Target;
}

trait AsRef<T: ?Sized> {
  fn as_ref(&self) -> &T;
}

trait AsMut<T: ?Sized> {
  fn as_mut(&mut self) -> &mut T;
}

trait From<T>: Sized {
  fn from(value: T) -> Self;
}

trait Into<T>: Sized {
  fn into(self) -> T;
}

// Blanket implementation
impl<T, U> Into<U> for T where U: From<T> {
  fn into(self) -> U {
    U::from(self)
  }
}

trait ToString {
  fn to_string(&self) -> String;
}

// For immutable indexing, e.g. w[i] (*Index::index(&w, i))
trait Index<Idx: ?Sized> {
  type Output: ?Sized;
  fn index(&self, index: Idx) -> &Self::Output;
}

// For mutable indexing, e.g. `w[i] = value`, `&mut w[i]`
trait IndexMut<Idx: ?Sized>: Index<Idx> {
  fn index_mut(&mut self, index: Idx) -> &mut Self::Output;
}
```

### Generic Traits

```rust title="Generic Traits"
use std::ops::Index;

struct W(String);

impl Index<usize> for W {
  type Output = str;

  fn index(&self, idx: usize) -> &Self::Output {
    &self.0[idx..idx + 1]
  }
}

fn byte<T: Index<usize, Output = str>>(w: &T, i: usize) -> &str {
  &w[i]
}

fn index() {
  let w = W(String::from("hello"));
  //h, e
  println!("{}, {}", byte(&w, 0), byte(&w, 1));
}
```

### Lifetimes in Traits

```rust title="Lifetimes in Traits"
trait Trim<'a>: Sized {
  fn trim(input: &'a str) -> &'a str;
}

// Implement Trim<'1>, Trim<'2>, etc. for String
impl<'a> Trim<'a> for String {
  fn trim(input: &'a str) -> &'a str {
    input.trim()
  }
}

// Implement Trim<'1> for `&'1 str`, Trim<'2> for `&'2 str`, etc.
impl<'a> Trim<'a> for &'a str {
  fn trim(input: &'a str) -> &'a str {
    input.trim()
  }
}

// No outer lifetime specifier for Trim<'a> to tie 'a to, for<'a> used to require the implementation
// to work for any possible 'a
fn foo<T: for<'a> Trim<'a>>() {
  let s = String::from("  hello  ");
  println!("{}, {}", T::trim(&s), T::trim("  world  "));
}

fn lifetime() {
  // String implements Trim<'a> for any possible 'a.
  //hello, world
  foo::<String>();
  /* `&'a str` needs to tie 'a to an outer lifetime specifier and works only for that lifetime.
   * Error: implementation of Trim is not general enough
   * Trim<'0> would have to be implemented for the type &str, for any lifetime '0
   * but Trim<'1> is actually implemented for the type &'1 str, for some specific lifetime '1
  foo::<&str>();
  */
}
```
