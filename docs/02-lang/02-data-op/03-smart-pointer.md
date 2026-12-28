---
title: 2.2.3. Smart Pointers
---

Although variables holding heap values operate similarly to unique smart pointers, and references can point to data without taking ownership, Rust still provides smart pointers to explicitly point to heap data with ownership. For instance, types cannot contain themselves as `struct Node { next: Node }`, while using references like `struct Node<'a> { next: Option<&'a Node<'a>> }` introduces unnecessary complexity to manage ownership, lifetimes, and mutation. Smart pointers with ownership remain the appropriate way to handle this use case — `struct Node { next: Option<Box<Node>> }`.

smart pointers implement the Deref and Drop traits.

When you have a type whose size can’t be known at compile time, and you want to use a value of that type in a context that requires an exact size: Recursive types
When you have a large amount of data, and you want to transfer ownership but ensure that the data won’t be copied when you do so
When you want to own a value, and you care only that it’s a type that implements a particular trait rather than being of a specific type: Trait objects

`Box<T>` acts as unique smart pointers. Apart from recursive types, it is commonly used to point to heap trait objects as `Box<dyn Trait>`, where `dyn Trait` represents all concrete types implementing `Trait`, and all objects of those types are regarded as objects of that trait. In Rust, traits specify virtual functions, so `dyn Trait` is not a generic type, while concrete pointers can be coerced to trait pointers, which are fat pointers with `data_ptr` and `vtable_ptr`. If `T` implements `Trait`, `&T` or `Box<T>` can be coerced to `&dyn Trait` or `Box<dyn Trait>` respectively, referred to as unsized coercion. The compiler sets `data_ptr` to the concrete pointer value and `vtable_ptr` to the static address of the virtual function table for `T` implementing `Trait`. Note that there is one virtual function table for each type implementing each trait, all determined at compile time. Both `&dyn Trait` and `Box<dyn Trait>` are used to dynamically bind virtual functions.

Although `Box<T>` implements `Deref<Target = T>`/`DerefMut<Target = T>`, so `&Box<i32>`/`&mut Box<i32>` can be coerced to `&i32`/`&mut i32`, the compiler prioritises unsized coercion for the `&dyn Trait`/`&mut dyn Trait` site. This implies that `&Box<dyn Trait>`/`&mut Box<dyn Trait>` cannot be coerced to `&dyn Trait`/`&mut dyn Trait` via deref coercion, while treated as `&T` for unsized coercion requiring `T` (`Box<dyn Trait>`) to implement `Trait`. While deref coercion fails in this case, the `AsRef<T>`/`AsMut<T>` trait with the `as_ref`/`as_mut` method can be used for types to act as references. For example, `String` and `Box<T>` implement `AsRef<T>`/`AsMut<T>`, where `as_ref`/`as_mut` returns `&str`/`&mut str` for `String` and `&T`/`&mut T` (`&dyn Trait`/`&mut dyn Trait`) for `Box<T>` (`Box<dyn Trait>`). Note that `AsRef<T>::as_ref`/`AsMut<T>::as_mut` returns a reference while projection methods such as `Option<T>::as_ref`/`Option<T>::as_mut` return a wrapper. Additionally, since `Box<T>` implements `Deref`/`DerefMut`, `&*`/`&mut *` can be used on `Box<dyn Trait>` for the same effect as `AsRef::as_ref`/`AsMut::as_mut`.

On the other hand, `Box<dyn Trait>` with ownership cannot be created from `&dyn Trait` without ownership, unless the trait specifies a dedicated copy or clone method for types to implement. Note that `Clone` is not dyn-compatible since the `clone` method returns `Self`, but the dedicated clone method returns `Box<dyn Trait>` with compile-time determined size. It can be created from concrete objects via `Box<T>::new(x: T) -> Self`, which boxes (moves, or copies if `T` implements `Copy`) the object from the stack onto the heap, unless `T` is zero-sized. Note that `Box<T>` boxes data of type `T`. For example, `Box<String>` boxes `String` variables holding heap `str` values, while `Box<str>` points to heap `str` values. The `String::into_boxed_str` method can convert `String` variables into `Box<str>`.

### `Box<T>`

```rust title="Trait Pointers"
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

fn trait_ptr() {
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
  // Box<Cat>::as_ref() -> &Cat -> &dyn Speak
  //Meow!
  converse(cat.as_ref());
  // &*Box<Cat> -> &Cat -> &dyn Speak
  //Meow!
  converse(&*cat);
}
```

```rust title="Data Boxes"
fn data_box() {
  let s = String::from("hello");
  //Type: Box<String>
  let mut b = Box::new(s);
  /*
  //Type: Box<str>
  let b = s.into_boxed_str();
  */
  /* String has push_str but str not */
  b.push_str(", world");
  // Box<String>: hello, world
  // Box<str>: hello
  println!("{b}");
}
```

In single-threaded contexts, interior mutability wrappers `Cell<T>` and `RefCell<T>` can be used for mutation via immutable references, while `Mutex<T>` and `RwLock<T>` can synchronise mutation across multiple threads. immutable references -> shared references, mutable references -> exclusive references
