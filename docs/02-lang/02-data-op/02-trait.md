---
title: 2.2.2. Traits
---

Instead of classes and inheritance, Rust provides traits, which support virtual functions. If `T` implements `Trait`, the compiler generates the vtable for the `T`-`Trait` pair once `T` is ever coerced to `dyn Trait` for dynamic binding. Note that `dyn Trait` is not a generic type, but rather an unsized type (`!Sized`) representing any type implementing `Trait`. For dynamic binding, implementation types with various sizes need to be accessed uniformly via pointers. Specifically, the compiler applies unsized coercion on references and smart pointers, such as from `&T` to `&dyn Trait` and from `Box<T>` to `Box<dyn Trait>`. The resulting trait pointer is a fat pointer with `dptr` pointing to the object and `vptr` pointing to the static `T`-`Trait` vtable. Furthermore, unsized coercion (dynamic binding) requires `Trait` to be dyn-compatible. For example, it can have neither generic methods nor associated functions without receivers, and methods can neither take nor return `Self` by value (whose size can be determined at compile time only for static binding).

A type can implement multiple traits, each with its own independent vtable, which is generated only for unsized coercion, without overheads if there is only static binding. Note that neither types nor traits support inheritance. While Rust allows supertraits, such as `trait Copy: Clone` and `trait DerefMut: Deref`, they simply act as syntactic sugar for trait bounds on `Self` (`trait Copy where Self: Clone` and `trait DerefMut where Self: Deref`). They remain distinct traits that a type must implement separately. Ultimately, composition over inheritance decouples interfaces from any data or states of implementation types, resolving the traditional tightly coupled is-a relationship into loosely coupled has-a/can-do relationships.

Traits also support generics. Not only can traits be generic over type parameters, they can also define type members, referred to as associated types. Generic traits can be instantiated to distinct concrete traits with concrete parameter types as inputs. For example, `String` implements `AsRef<str>`, `AsMut<str>`, and `AsRef<[u8]>` separately. Generic traits can also be implemented with generic parameter types from the implementation as inputs, such as `impl<T> From<T> for W<T>`. In contrast, trait implementations can associate type members with specified types for the implementation as outputs. Compared to generic type parameters, which can potentially be instantiated to any concrete types, associated types are determined by each implementation type, while the implementation can still associate them with its own generic types. For example, `Deref` defines an associated type `Target`. While `String` implements `Deref` associating `Target` with concrete `str` as `Deref<Target = str>`, `Box<T>` associates that `Target` with its generic `T` as `Deref<Target = T>`.

Furthermore, traits can be implemented for generic `T` (in addition to types generic over type parameters such as `Box<T>`), referred to as a blanket implementation. For example, the standard library implements the `ToString` trait for `T` under the `T: Display + ?Sized` bound, allowing any type implementing the `Display` trait to be converted to `String`. Trait bounds on generic types serve as type filter conditions. Another example is `impl<T: Copy> Copy for W<T>`, which conditionally implements `Copy` for `W<T>` only if `T` implements `Copy`. Note that generic `T` implicitly carries the `T: Sized` bound by default, whereas `?Sized` (maybe sized) opts out of that default.

Traits can also be generic over lifetime parameters like `trait Trait<'a>` for references used in the trait to be tied to specified lifetimes. Additionally, lifetime specifiers can be used in trait bounds to require any reference contained within implementation types to outlive specified lifetimes. For example, `T: Trait + 'static` requires that `T` implements `Trait` and contains no non-static references.

Decoupling interfaces from data implies that programs can potentially implement any trait for any type. To maintain coherence — guaranteeing at most one implementation per type-trait pair — Rust enforces the orphan rule, disallowing orphan implementations where neither the trait nor the type is defined in the current crate. However, `impl ForeignTrait<LocalType> for ForeignType` is allowed because `ForeignTrait<LocalType>` is distinct. Additionally, types annotated with `#[fundamental]`, such as `&T`, `&mut T`, and `Box<T>`, are transparent to the orphan rule. For example, `Box<MyStruct>` is treated as `MyStruct` for coherence checking.

```rust
pub trait Drop {
    fn drop(&mut self);
}

pub trait Copy: Clone { }

pub trait Clone: Sized {
    fn clone(&self) -> Self;
    // Also provides a default `clone_from` method
}

pub trait Deref {
    type Target: ?Sized;
    fn deref(&self) -> &Self::Target;
}

pub trait DerefMut: Deref {
    fn deref_mut(&mut self) -> &mut Self::Target;
}

struct MyBox<T>(T);

impl<T> MyBox<T> {
    fn new(x: T) -> MyBox<T> {
        MyBox(x)
    }
}

impl Clone for MyCopyType {
    fn clone(&self) -> Self {
        *self // Performs the implicit Copy
    }
}

impl<T> Deref for MyBox<T> {
    type Target = T;

    fn deref(&self) -> &Self::Target {
        &self.0
    }
}

fn deref() {
    let x = 5;
    let y = MyBox::new(x);

    assert_eq!(5, x);
    assert_eq!(5, *y);
}
```
