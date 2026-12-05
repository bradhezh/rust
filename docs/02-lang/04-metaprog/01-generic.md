---
title: 2.4.1. Generics
---

Similarly to types, reference lifetimes are essentially static contracts determined at compile time, which typically do not exist and therefore cannot be manipulated at runtime in traditional statically typed languages. Generic programming provides a way to make these rigid contracts programmable, based on the compiler supporting parameterised types and lifetimes used in contract logic to generate flexible contracts. While traditional code is executed by the machine and reusable across different runtime data, generic code is executed by the compiler and reusable across different static contracts (particularly types). Unlike dynamic types and decorators relying on runtime metadata, generic programming operates purely at compile time for zero-cost abstractions — the priority of Rust's design philosophy.

But we can’t implement external traits on external types. it isn’t possible to call the default implementation from an overriding implementation of that same method. Implementations of a trait on any type that satisfies the trait bounds are called blanket implementations and are used extensively in the Rust standard library. For example, the standard library implements the ToString trait on any type that implements the Display trait.

```rust
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
pub fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
pub fn notify<T: Summary + Display>(item: &T) {...}
pub fn notify(item: &(impl Summary + Display)) {...}
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {...}
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{...}
fn returns_summarizable() -> impl Summary {...}

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("The largest member is x = {}", self.x);
        } else {
            println!("The largest member is y = {}", self.y);
        }
    }
}

impl<T: Display> ToString for T {
    // --snip--
}
```

There is no way to define a struct that inherits the parent struct’s fields and method implementations without using a macro.

Rust instead uses generics to abstract over different possible types and trait bounds to impose constraints on what those types must provide. This is sometimes called bounded parametric polymorphism.

Rust has chosen a different set of trade-offs by not offering inheritance. Inheritance is often at risk of sharing more code than necessary. Subclasses shouldn’t always share all characteristics of their parent class but will do so with inheritance. This can make a program’s design less flexible. It also introduces the possibility of calling methods on subclasses that don’t make sense or that cause errors because the methods don’t apply to the subclass. In addition, some languages will only allow single inheritance (meaning a subclass can only inherit from one class), further restricting the flexibility of a program’s design. For these reasons, Rust takes the different approach of using trait objects instead of inheritance to achieve polymorphism at runtime.

If you’ll only ever have homogeneous collections, using generics and trait bounds is preferable because the definitions will be monomorphized at compile time to use the concrete types. On the other hand, with the method using trait objects, one Screen instance can hold a `Vec<T>` that contains a `Box<Button>` as well as a `Box<TextField>`.

Does types REALLY need to be dynamic?
