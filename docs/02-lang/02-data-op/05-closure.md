---
title: 2.2.5. Closures
---

Closures are a special kind of function. In general, functions can access data not only in their execution contexts, but also in their definition contexts. In compiled languages, the execution context of a function is its call stack, while the definition context of functions is typically the global one corresponding to the static area.

However, callbacks might be part of a larger cohesive piece of logic, such as handlers for synchronous iterations or asynchronous events. Defining them as standalone functions in the global context might break business logic into fragments and require manual data plumbing between their execution contexts, which is poor design. Modern languages solve this with closures, which can be defined within a function execution context to keep business logic cohesive within that function.

For synchronous operations, closures run in the same execution context of the enclosing function where they are defined, whereas for asynchronous operations, closures run later in their own separate execution contexts. For an async closure to access data from its definition context that differs from its execution context, that required data must remain alive. To achieve this in compiled languages, async closures capture required data from the call stack onto the heap and hold it for execution.
